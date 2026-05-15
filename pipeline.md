gitlab-ci-inventory-rest-war.ym

variables:
  IMAGE: "$DOCKER_REGISTRY_URL/mdoi/${CI_PROJECT_NAME}/${CI_COMMIT_BRANCH}"
  GIT_STRATEGY: clone
  DOCKER_HOST: tcp://localhost:2375
  # DOCKER_HOST: tcp://docker:2375
  DOCKER_TLS_CERTDIR: ""

services:
  - docker:19.03.12-dind

stages:
  - build
  #- KIUWAN_SCAN
  - test

#include:
#  - project: 'ssdlc/pipeline-abstraction'
#    ref: 'v2.4.3'
#    file: '/templates/code-scan/template.yml'
#    inputs:
#      job_name: "KIUWAN_SCAN"
#      prodsec_image_tag: "v2.4.3"
#      job_tag: "mdoi-dev-k8s-runner"
#      job_stage: "KIUWAN_SCAN"
#      job_allow_failure: "true"
#      kiuwan_appname: "MDOI-U-1790"
#      kiuwan_username: "tu-MDOI-U-1790"
#      kiuwan_password: "7Asrm4XVgWkr"
#      kiuwan_label: "${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}${CI_COMMIT_TAG}-${CI_PIPELINE_IID}${KIUWAN_LABEL}"
#      app_name_defect_dojo: "U-1790-MDOI"
#      use_bc_proxy: "true"
#      verbose: ""
#      job_rule: '$CI_COMMIT_BRANCH || $CI_COMMIT_TAG'
#      prevent_import_to_defect_dojo: "${PREVENT_IMPORT_TO_DEFECT_DOJO}"
#      exclude_pattern: "**/src/test/**,**/__MACOSX/**,**/*.min.js,**/*.Designer.vb,**/*.designer.vb,**/*Reference.vb,**/*Service.vb,**/*Silverlight.vb,**/*.Designer.cs,**/*.designer.cs,**/*Reference.cs,**/*Service.cs,**/*Silverlight.cs,**/.*,**/Pods/BuildHeaders/**/*.h,**/Pods/Headers/**/*.h,**/node_modules/**,**/bower_components/**,**/target/**,**/bin/**,**/obj/**,**/dist/**,**/lib/**,**/*.html,**/*.htm,**/*.xhtml"  

############################################################################################################################
# Build war package
build_artifact:
  stage: build
  image: docker-releases.dot-portal.de.pri.o2.com/mdoi/javamaven:1.0.1
  script:
    - cd ${CI_PROJECT_DIR}
    - echo ${CI_PIPELINE_IID}
    - PACKAGE=${CI_PIPELINE_IID}_${WAR_NAME}
    - echo ${PACKAGE}
    - sed -i 's/model/'${CI_PIPELINE_IID}'/g' ${CI_PROJECT_DIR}/scripts/update_version.sh
    - sh ${CI_PROJECT_DIR}/scripts/update_version.sh
    
    - mvn -s m2_config/settings.xml clean install -B -U -PdefaultProfile,platform-security,flexnet,ci -Dmaven.test.skip=true

    - mkdir extracted_war
    - unzip ${CI_PROJECT_DIR}/target/${WAR_NAME} -d extracted_war
    - cp ${CI_PROJECT_DIR}/configs/context.xml ${CI_PROJECT_DIR}/extracted_war/META-INF/
    - cd extracted_war
    - zip -r ../${PACKAGE} *
    
    #- mv ${CI_PROJECT_DIR}/target/${WAR_NAME} ${CI_PROJECT_DIR}/target/${PACKAGE}
    
    - curl -v --user ${NEXUS_LOGIN}:${NEXUS_PASSWORD} --upload-file "${CI_PROJECT_DIR}/${PACKAGE}" https://dot-portal.de.pri.o2.com/nexus/repository/raw-private_hosted/mdoi/rest-showcase/${PACKAGE}
  
  rules:
    # - if: $CI_COMMIT_BRANCH =~ /^(develop|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/ || ($CI_COMMIT_BRANCH =~ /^(master|release)$/ && $CI_COMMIT_TAG)
    # - if: $CI_COMMIT_BRANCH =~ /^(DevOps_NewCI_200225)$/
    - if: $CI_COMMIT_BRANCH =~ /^(develop|release|master|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/
  allow_failure: false
  when: manual
  tags:
    - ${gitlab_dev_k8s_runner}

############################################################################################################
kiuwan-bl-analysis:
  stage: test
  tags:
    - ${gitlab_dev_k8s_runner}
  image:
    name: $DOCKER_REGISTRY_URL/mdoi/kla:latest
  rules:
    - if: $CI_COMMIT_BRANCH =~ /^(develop|release|master|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/ || $CI_COMMIT_TAG
  script:
    # Run the scan
    - /usr/KiuwanLocalAnalyzer/bin/agent.sh -n MDOI-U-1790 -s $CI_PROJECT_DIR -l "${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}-${CI_PIPELINE_IID}" -c --user ${KIUWAN_USER} --pass ${KIUWAN_PASSWD} --wait-for-results --change-request "${CI_PROJECT_NAME}"
    # Store the exit code in a variable
    - status=$?
    # run the promotion
    - echo "running promotion..."
    - /usr/KiuwanLocalAnalyzer/bin/agent.sh --promote-to-baseline -n MDOI-U-1790 -l "${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}-${CI_PIPELINE_IID}" --user ${KIUWAN_USER} --pass ${KIUWAN_PASSWD} -pbl "Promoted ${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}-${CI_PIPELINE_IID}" --change-request "${CI_PROJECT_NAME}"
    - echo $status
    # and exit with the scan return code in order to let the pipeline fail or not
    - exit $status    
  allow_failure: true
############################################################################################################




############################################################################################################
sonarqube-check:
  stage: test
  tags:
    - ${gitlab_dev_k8s_runner}
  image:
    name: $DOCKER_REGISTRY_URL/maven:3.9.3-eclipse-temurin-17
    entrypoint: [""]
  variables:
    SONAR_USER_HOME: "${CI_PROJECT_DIR}/.sonar"  # Defines the location of the analysis task cache
    GIT_DEPTH: "0"  # Tells git to fetch all the branches of the project, required by the analysis task
  cache:
    key: "${CI_JOB_NAME}"
    paths:
      - .sonar/cache
  script:
    - mvn -s m2_config/settings.xml verify sonar:sonar -Dsonar.qualitygate.wait=true -Dsonar.host.url=$SONAR_SERVER -Dsonar.token=$SONAR_TOKEN
    # - mvn -s configs/settings.xml verify sonar:sonar -Dsonar.qualitygate.wait=true 
  allow_failure: true
  rules:
#    - if: $CI_COMMIT_BRANCH =~ /^(develop|release|master|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/ || $CI_COMMIT_TAG
    - if: $CI_COMMIT_BRANCH =~ /^(develop|release|master|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/
############################################################################################################

=====================================================

gitlab-ci-inventory-ui-war.yml


variables:
  IMAGE: "$DOCKER_REGISTRY_URL/mdoi/${CI_PROJECT_NAME}/${CI_COMMIT_BRANCH}"
  GIT_STRATEGY: clone
  DOCKER_HOST: tcp://localhost:2375
  # DOCKER_HOST: tcp://docker:2375
  DOCKER_TLS_CERTDIR: ""

services:
  - docker:19.03.12-dind

stages:
  - build
  - test

#include:
#  - project: 'ssdlc/pipeline-abstraction'
#    ref: 'v2.4.3'
#    file: '/templates/code-scan/template.yml'
#    inputs:
#      job_name: "KIUWAN_SCAN"
#      prodsec_image_tag: "v2.4.3"
#      job_tag: "mdoi-dev-k8s-runner"
#      job_stage: "KIUWAN_SCAN"
#      job_allow_failure: "true"
#      kiuwan_appname: "MDOI-U-1790"
#      kiuwan_username: "tu-MDOI-U-1790"
#      kiuwan_password: "7Asrm4XVgWkr"
#      kiuwan_label: "${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}${CI_COMMIT_TAG}-${CI_PIPELINE_IID}${KIUWAN_LABEL}"
#      app_name_defect_dojo: "U-1790-MDOI"
#      use_bc_proxy: "true"
#      verbose: ""
#      job_rule: '$CI_COMMIT_BRANCH || $CI_COMMIT_TAG'
#      prevent_import_to_defect_dojo: "${PREVENT_IMPORT_TO_DEFECT_DOJO}"
#      exclude_pattern: "**/src/test/**,**/__MACOSX/**,**/*.min.js,**/*.Designer.vb,**/*.designer.vb,**/*Reference.vb,**/*Service.vb,**/*Silverlight.vb,**/*.Designer.cs,**/*.designer.cs,**/*Reference.cs,**/*Service.cs,**/*Silverlight.cs,**/.*,**/Pods/BuildHeaders/**/*.h,**/Pods/Headers/**/*.h,**/node_modules/**,**/bower_components/**,**/target/**,**/bin/**,**/obj/**,**/dist/**,**/lib/**,**/*.html,**/*.htm,**/*.xhtml"

############################################################################################################################
# Build war package
build_artifact:
  stage: build
  image: docker-releases.dot-portal.de.pri.o2.com/mdoi/javamaven:1.0.1
  script:
    - cd ${CI_PROJECT_DIR}
    - echo ${CI_PIPELINE_IID}
    - PACKAGE=${CI_PIPELINE_IID}_${WAR_NAME}
    - echo ${PACKAGE}
    - sed -i 's/model/'${CI_PIPELINE_IID}'/g' ${CI_PROJECT_DIR}/scripts/update_version.sh
    - sh ${CI_PROJECT_DIR}/scripts/update_version.sh
    
    - mvn -s m2_config/settings.xml clean install -B -U -PdefaultProfile,platform-security,flexnet,ci -Dmaven.test.skip=true

    - mv ${CI_PROJECT_DIR}/target/${WAR_NAME} ${CI_PROJECT_DIR}/target/${PACKAGE}
    
    - curl -v --user ${NEXUS_LOGIN}:${NEXUS_PASSWORD} --upload-file "${CI_PROJECT_DIR}/target/${PACKAGE}" https://dot-portal.de.pri.o2.com/nexus/repository/raw-private_hosted/mdoi/ui-showcase/${PACKAGE}
  
  rules:
    # - if: $CI_COMMIT_BRANCH =~ /^(develop|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/ || ($CI_COMMIT_BRANCH =~ /^(master|release)$/ && $CI_COMMIT_TAG)
    # - if: $CI_COMMIT_BRANCH =~ /^(DevOps_NewCI_200225)$/
    - if: $CI_COMMIT_BRANCH =~ /^(develop|release|master|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/
  allow_failure: false
  when: manual
  tags:
    - ${gitlab_dev_k8s_runner}


############################################################################################################
kiuwan-bl-analysis:
  stage: test
  tags:
    - ${gitlab_dev_k8s_runner}
  image:
    name: $DOCKER_REGISTRY_URL/mdoi/kla:latest
  rules:
    - if: $CI_COMMIT_BRANCH =~ /^(develop|release|master|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/ || $CI_COMMIT_TAG
  script:
    # Run the scan
    - /usr/KiuwanLocalAnalyzer/bin/agent.sh -n MDOI-U-1790 -s $CI_PROJECT_DIR -l "${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}-${CI_PIPELINE_IID}" -c --user ${KIUWAN_USER} --pass ${KIUWAN_PASSWD} --wait-for-results --change-request "${CI_PROJECT_NAME}"
    # Store the exit code in a variable
    - status=$?
    # run the promotion
    - echo "running promotion..."
    - /usr/KiuwanLocalAnalyzer/bin/agent.sh --promote-to-baseline -n MDOI-U-1790 -l "${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}-${CI_PIPELINE_IID}" --user ${KIUWAN_USER} --pass ${KIUWAN_PASSWD} -pbl "Promoted ${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}-${CI_PIPELINE_IID}" --change-request "${CI_PROJECT_NAME}"
    - echo $status
    # and exit with the scan return code in order to let the pipeline fail or not
    - exit $status    
  allow_failure: true
############################################################################################################



############################################################################################################
sonarqube-check:
  stage: test
  tags:
    - ${gitlab_dev_k8s_runner}
  image:
    name: $DOCKER_REGISTRY_URL/maven:3.9.3-eclipse-temurin-17
    entrypoint: [""]
  variables:
    SONAR_USER_HOME: "${CI_PROJECT_DIR}/.sonar"  # Defines the location of the analysis task cache
    GIT_DEPTH: "0"  # Tells git to fetch all the branches of the project, required by the analysis task
  cache:
    key: "${CI_JOB_NAME}"
    paths:
      - .sonar/cache
  script:
    - mvn -s m2_config/settings.xml verify sonar:sonar -Dsonar.qualitygate.wait=true -Dsonar.host.url=$SONAR_SERVER -Dsonar.token=$SONAR_TOKEN
    # - mvn -s configs/settings.xml verify sonar:sonar -Dsonar.qualitygate.wait=true 
  allow_failure: true
  rules:
#    - if: $CI_COMMIT_BRANCH =~ /^(develop|release|master|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/ || $CI_COMMIT_TAG
    - if: $CI_COMMIT_BRANCH =~ /^(develop|release|master|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/
###########################################################################################################


Gitlab ciwar .yml:

variables:
  IMAGE: "$DOCKER_REGISTRY_URL/mdoi/${CI_PROJECT_NAME}/${CI_COMMIT_BRANCH}"
  GIT_STRATEGY: clone
  DOCKER_HOST: tcp://localhost:2375
  # DOCKER_HOST: tcp://docker:2375
  DOCKER_TLS_CERTDIR: ""

services:
  - docker:19.03.12-dind

stages:
  - CodeReadySanity
  - build
  - test
  - EventCodeReady
  - deploy_dev
  - deploy_test
  - deploy_preprod
  - deploy_prod

###################### DORA SCRIPT #################################################
.global_extract_commit_message: &global_extract_commit_message
  - |
    commit_message=""
    regex="${DORA_REGEX}"
    if git log origin/$CI_MERGE_REQUEST_SOURCE_BRANCH_NAME >/dev/null 2>&1; then
      echo "✅ Found logs for source branch: $CI_MERGE_REQUEST_SOURCE_BRANCH_NAME"
      commit_message=$(git log -1 --pretty=%B origin/$CI_MERGE_REQUEST_SOURCE_BRANCH_NAME)
    elif [[ -n "$CI_COMMIT_MESSAGE" ]]; then
      commit_message="$CI_COMMIT_MESSAGE"
    elif [[ -n "$CI_MERGE_REQUEST_TITLE" ]]; then
      commit_message="$CI_MERGE_REQUEST_TITLE"
    else
      echo "❌ Naming convention failed."
      exit 1
    fi
    echo "📘 Final commit message:"
    echo "$commit_message"    
    # 1️⃣ Try regex-based extraction (correct & safe)
    TICKETNUMBER=$(echo "${commit_message}" | grep -oE "${regex}" | head -n1)
    # 2️⃣ Fallback to legacy behavior if regex not found
    if [[ -z "$TICKETNUMBER" ]]; then
      echo "⚠️ Regex not found, falling back to legacy extraction"
      TICKETNUMBER=$(echo "${commit_message}" | head -n1 | awk -F':' '{print $1}')
    fi
    # 3️⃣ Final safety: strip whitespace & newlines
    TICKETNUMBER=$(echo "$TICKETNUMBER" | tr -d '\r\n' | xargs)
    export TICKETNUMBER
    echo "📌 Ticket Number: $TICKETNUMBER"


# Global eventCodeReady script execution
.global_trigger_eventCodeReady_script: &global_trigger_eventCodeReady_script
  - |
    curl -o eventCodeReady.sh ${DORA_GITURL}/eventCodeReady.sh
    sed -i 's/\r$//' eventCodeReady.sh
    chmod +x eventCodeReady.sh
    echo "▶ Executing eventCodeReady script..."
    echo "${CI_PROJECT_NAME}"
    echo "${CI_PROJECT_ID}"
    echo "${ICT_BASE64_TOKEN}"
    echo "${TICKETNUMBER}"
    ./eventCodeReady.sh "${CI_PROJECT_TITLE}" "${CI_PROJECT_ID}" "${ICT_BASE64_TOKEN}" "${TICKETNUMBER}"



# Global eventDeployReady script execution
.global_trigger_eventDeployReady_script: &global_trigger_eventDeployReady_script
  - |
    curl -o eventDeployReady.sh ${DORA_GITURL}/eventDeployReady.sh
    sed -i 's/\r$//' eventDeployReady.sh
    chmod +x eventDeployReady.sh
    echo "▶ Executing eventDeployReady script..."
    echo "${CI_PROJECT_NAME}"
    echo "${CI_PROJECT_ID}"
    echo "${ICT_BASE64_TOKEN}"
    echo "${TICKETNUMBER}"
    ./eventDeployReady.sh "${CI_PROJECT_TITLE}" "${CI_PROJECT_ID}" "${ICT_BASE64_TOKEN}" "${TICKETNUMBER}" $EXTRA_ARGS


######################################
#        JOB: CodeReadySanity
######################################
CodeReadySanity:
  stage: CodeReadySanity
  variables:
    DORA_REGEX: '${COMMIT_RULE}'
    DORA_EXAMPLE: "MCPQC-1234:Feature:Feature XYZ implemented"
    DORA_GUIDE: "[Feature ID]:[Type of ticket]:[team internal message]"
    GIT_STRATEGY: none
  script:
    - *global_extract_commit_message
  only:
       - merge_requests
  allow_failure: true
  tags:
    - ${gitlab_dev_k8s_runner}
  

######################################
#        JOB: EventCodeReady
######################################
EventCodeReady:
  stage: EventCodeReady
  script:
    - *global_extract_commit_message
    - echo ${TICKET_NUMBER}
    - apt-get update && apt-get install -y curl
    - *global_trigger_eventCodeReady_script
  allow_failure: true
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event" && $CI_MERGE_REQUEST_TARGET_BRANCH_NAME =~ /(?i)^develop$/'
  tags:
     - ${gitlab_dev_k8s_runner}




############################################################################################################
# Build docker image
build_artifact:
  stage: build
  image: $DOCKER_REGISTRY_URL/docker:24.0.9
  variables:
    BUILD_NUMBER: ${CI_PIPELINE_IID}
    BUILD_URL: ${CI_PIPELINE_URL}
    BUILD_TAG: ${CI_JOB_NAME}-${CI_PIPELINE_IID}
    GIT_HASH: ${CI_COMMIT_SHA}
  script:
    - apk add git
    - export GIT_COMMIT_LOG=$(git log --no-merges --pretty=format:"%h %<(40)%cD %<(25)%an %s" -n100)
    - echo $GIT_COMMIT_LOG
    - export BUILD_TIMESTAMP=$(date -u)
    - echo "$BUILD_TIMESTAMP"
    - env | sort
    - docker login -u ${DOCKER_REGISTRY_LOGIN} -p ${DOCKER_REGISTRY_PASSWORD} ${DOCKER_REGISTRY_URL}
    - docker build --build-arg HTTP_PROXY=http://10.169.127.8:8080 --build-arg HTTPS_PROXY=http://10.169.127.8:8080 --build-arg BUILD_NUMBER=${BUILD_NUMBER} --build-arg BUILD_URL=${BUILD_URL} --build-arg BUILD_TAG=${BUILD_TAG} --build-arg BUILD_TIMESTAMP="$BUILD_TIMESTAMP" --build-arg GIT_HASH=${GIT_HASH} --build-arg GIT_COMMIT_LOG="$GIT_COMMIT_LOG" -t ${IMAGE}:${CI_PIPELINE_IID} -t ${IMAGE}:latest .
    - echo ${IMAGE}:${CI_PIPELINE_IID}
    - docker push ${IMAGE}:${CI_PIPELINE_IID}
    - docker push ${IMAGE}:latest
  rules:
    # - if: $CI_COMMIT_BRANCH =~ /^(develop|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/ || ($CI_COMMIT_BRANCH =~ /^(master|release)$/ && $CI_COMMIT_TAG)
    - if: $CI_COMMIT_BRANCH =~ /^(develop|master|release|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/
  allow_failure: false
  tags:
    - ${gitlab_dev_k8s_runner}

build_tag:
  stage: build
  image: $DOCKER_REGISTRY_URL/docker:24.0.9
  variables:
    DOCKER_IMAGE: "$DOCKER_REGISTRY_URL/mdoi/${CI_PROJECT_NAME}/master"
    BUILD_NUMBER: ${CI_PIPELINE_IID}
    BUILD_URL: ${CI_PIPELINE_URL}
    BUILD_TAG: ${CI_JOB_NAME}-${CI_PIPELINE_IID}
    GIT_HASH: ${CI_COMMIT_SHA}
  script:
    - apk add git
    - export GIT_COMMIT_LOG=$(git log --no-merges --pretty=format:"%h %<(40)%cD %<(25)%an %s" -n100)
    - echo $GIT_COMMIT_LOG
    - export BUILD_TIMESTAMP=$(date -u)
    - echo "$BUILD_TIMESTAMP"
    - env | sort
    - docker login -u ${DOCKER_REGISTRY_LOGIN} -p ${DOCKER_REGISTRY_PASSWORD} ${DOCKER_REGISTRY_URL}
    - docker build --build-arg HTTP_PROXY=http://10.169.127.8:8080 --build-arg HTTPS_PROXY=http://10.169.127.8:8080 --build-arg BUILD_NUMBER=${BUILD_NUMBER} --build-arg BUILD_URL=${BUILD_URL} --build-arg BUILD_TAG=${BUILD_TAG} --build-arg BUILD_TIMESTAMP="$BUILD_TIMESTAMP" --build-arg GIT_HASH=${GIT_HASH} --build-arg GIT_COMMIT_LOG="$GIT_COMMIT_LOG" -t ${DOCKER_IMAGE}:${CI_COMMIT_TAG} -t ${DOCKER_IMAGE}:latest .
    - echo ${IMAGE}:${CI_COMMIT_TAG}
    - docker push ${DOCKER_IMAGE}:${CI_COMMIT_TAG}
    - docker push ${DOCKER_IMAGE}:latest
  rules:
    # - if: $CI_COMMIT_BRANCH =~ /^(develop|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/ || ($CI_COMMIT_BRANCH =~ /^(master|release)$/ && $CI_COMMIT_TAG)
    - if: $CI_COMMIT_TAG
  allow_failure: false
  tags:
    - ${gitlab_dev_k8s_runner}
#End of build dtage
##########################################################################################################################
# sonarqube-check:
#   stage: test
#   tags:
#     - ${gitlab_dev_k8s_runner}
#   image:
#     name: $DOCKER_REGISTRY_URL/maven:3-openjdk-11-slim
#     entrypoint: [""]
#   variables:
#     SONAR_USER_HOME: "${CI_PROJECT_DIR}/.sonar"  # Defines the location of the analysis task cache
#     GIT_DEPTH: "0"  # Tells git to fetch all the branches of the project, required by the analysis task
#   cache:
#     key: "${CI_JOB_NAME}"
#     paths:
#       - .sonar/cache
#   script:
#     - mvn -s configs/settings.xml verify sonar:sonar -Dsonar.qualitygate.wait=true -Dsonar.host.url=$SONAR_SERVER -Dsonar.login=$SONAR_TOKEN
#     # - mvn -s configs/settings.xml verify sonar:sonar -Dsonar.qualitygate.wait=true 
#   allow_failure: true
#   rules:
#     - if: $CI_COMMIT_BRANCH =~ /^(develop|release|master|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/ || $CI_COMMIT_TAG
############################################################################################################
kiuwan-bl-analysis:
  stage: test
  tags:
    - ${gitlab_dev_k8s_runner}
  image:
    name: $DOCKER_REGISTRY_URL/mdoi/kla:latest
  rules:
    - if: $CI_COMMIT_BRANCH =~ /^(develop|release|master|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/ || $CI_COMMIT_TAG
  script:
    # Run the scan
    - /usr/KiuwanLocalAnalyzer/bin/agent.sh -n MDOI-U-1790 -s $CI_PROJECT_DIR -l "${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}-${CI_PIPELINE_IID}" -c --user ${KIUWAN_USER} --pass ${KIUWAN_PASSWD} --wait-for-results --change-request "${CI_PROJECT_NAME}"
    # Store the exit code in a variable
    - status=$?
    # run the promotion
    - echo "running promotion..."
    - /usr/KiuwanLocalAnalyzer/bin/agent.sh --promote-to-baseline -n MDOI-U-1790 -l "${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}-${CI_PIPELINE_IID}" --user ${KIUWAN_USER} --pass ${KIUWAN_PASSWD} -pbl "Promoted ${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}-${CI_PIPELINE_IID}" --change-request "${CI_PROJECT_NAME}"
    - echo $status
    # and exit with the scan return code in order to let the pipeline fail or not
    - exit $status    
  allow_failure: true

# deploy_dev:
#   stage: deploy_dev
#   image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
#   variables:
#     CLUSTER: tefde-mdoi-gke-cluster-dev
#     ENVIRONMENT: ${CI_ENVIRONMENT_NAME}
#     NAMESPACE: ${CI_ENVIRONMENT_NAME}
#   environment:
#     name: ${HELM_PROJECT_NAME}-dev
#   before_script:
#     - echo "$SERVICE_ACCOUNT_KEY_DEV" > tefde-gcp-mdoi-dev-frontend.json
#     - gcloud auth activate-service-account project-sa@tefde-gcp-mdoi-dev-frontend.iam.gserviceaccount.com --key-file=tefde-gcp-mdoi-dev-frontend.json    
#     - gcloud container clusters get-credentials tefde-mdoi-gke-cluster-dev --region europe-west3 --project tefde-gcp-mdoi-dev-gke  
#   script:
#     - kubectl get pods -n tefde-mdoi-gke-dev-bpimdoi-namespace |grep 'web'
#     - curl -u ${DOCKER_REGISTRY_LOGIN}:${DOCKER_REGISTRY_PASSWORD} -L -X GET 'https://dot-portal.de.pri.o2.com/service/rest/v1/search/assets/download?repository=MDOI-release&group=mdoi&name=mdoi&maven.extension=war' --output 'blueplanet-inventory-ui.war' 
#     - ls -al 
#     - kubectl -n tefde-mdoi-gke-dev-bpimdoi-namespace cp ./blueplanet-inventory-ui.war web-0:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-ui.war
#     - kubectl -n tefde-mdoi-gke-dev-bpimdoi-namespace cp ./blueplanet-inventory-ui.war web-1:/bp2/data/web_process/cust/deployment/webapps//blueplanet-inventory-ui.war
#     - kubectl -n tefde-mdoi-gke-dev-bpimdoi-namespace cp ./blueplanet-inventory-ui.war web-2:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-ui.war
#   rules:
#     - if: $CI_COMMIT_BRANCH =~ /^(develop)$/
#   allow_failure: false
#   tags:
#     - ${gitlab_dev_ce_runner}

deploy_dev1:
  stage: deploy_dev
  image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
  variables:
    CLUSTER: tefde-mdoi-gke-cluster-dev-1
    ENVIRONMENT: ${CI_ENVIRONMENT_NAME}
    NAMESPACE: ${CI_ENVIRONMENT_NAME}
  environment:
    name: ${HELM_PROJECT_NAME}-dev1
  before_script:
    - echo "$SERVICE_ACCOUNT_KEY_DEV" > tefde-gcp-mdoi-dev-frontend.json
    - gcloud auth activate-service-account project-sa@tefde-gcp-mdoi-dev-frontend.iam.gserviceaccount.com --key-file=tefde-gcp-mdoi-dev-frontend.json    
    - gcloud container clusters get-credentials tefde-mdoi-gke-cluster-dev-1 --region europe-west3 --project tefde-gcp-mdoi-dev-gke
    - echo "DORA Before Deployments Details To Be Published as a DeployReady Event"
    - *global_extract_commit_message
    # Run event script for STARTED
    - |
        export EXTRA_ARGS="started ${CI_PIPELINE_IID} DEV1 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
    - *global_trigger_eventDeployReady_script    
  script:
    - kubectl get pods -n tefde-mdoi-gke-dev-1-bpimdoi-namespace |grep 'web'
    - curl -u ${DOCKER_REGISTRY_LOGIN}:${DOCKER_REGISTRY_PASSWORD} -L -X GET 'https://dot-portal.de.pri.o2.com/service/rest/v1/search/assets/download?repository=MDOI-release&group=mdoi&name=mdoi&maven.extension=war' --output 'blueplanet-inventory-rest.war' 
    - ls -al
    - pwd 
    - kubectl -n tefde-mdoi-gke-dev-1-bpimdoi-namespace cp ${CI_PROJECT_DIR}/blueplanet-inventory-rest.war web-0:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
    - kubectl -n tefde-mdoi-gke-dev-1-bpimdoi-namespace cp ${CI_PROJECT_DIR}/blueplanet-inventory-rest.war web-1:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
    - kubectl -n tefde-mdoi-gke-dev-1-bpimdoi-namespace cp ${CI_PROJECT_DIR}/blueplanet-inventory-rest.war web-2:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
  after_script:
   - echo "DORA After Deployments Details To Be Published as a DeployReady Event"
    ###############################################################################  
   - *global_extract_commit_message
    # Run event script for STARTED
   - |
        STATUS=${CI_JOB_STATUS}
        echo "Detected job status: ${STATUS}"
        export EXTRA_ARGS="${STATUS} ${CI_PIPELINE_IID} DEV1 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
   - *global_trigger_eventDeployReady_script
  rules:
    - if: $CI_COMMIT_BRANCH =~ /^(develop)$/
  allow_failure: false
  tags:
    - ${gitlab_dev_ce_runner}

deploy_dev2:
  stage: deploy_dev
  image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
  variables:
    CLUSTER: tefde-mdoi-gke-cluster-dev-2
    ENVIRONMENT: ${CI_ENVIRONMENT_NAME}
    NAMESPACE: ${CI_ENVIRONMENT_NAME}
  environment:
    name: ${HELM_PROJECT_NAME}-dev2
  before_script:
    - echo "$SERVICE_ACCOUNT_KEY_DEV" > tefde-gcp-mdoi-dev-frontend.json
    - gcloud auth activate-service-account project-sa@tefde-gcp-mdoi-dev-frontend.iam.gserviceaccount.com --key-file=tefde-gcp-mdoi-dev-frontend.json    
    - gcloud container clusters get-credentials tefde-mdoi-gke-cluster-dev-2 --region europe-west3 --project tefde-gcp-mdoi-dev-gke
    - echo "DORA Before Deployments Details To Be Published as a DeployReady Event"
    - *global_extract_commit_message
    # Run event script for STARTED
    - |
        export EXTRA_ARGS="started ${CI_PIPELINE_IID} DEV2 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
    - *global_trigger_eventDeployReady_script  
  script:
    - kubectl get pods -n tefde-mdoi-gke-dev-2-bpimdoi-namespace |grep 'web'
    - curl -u ${DOCKER_REGISTRY_LOGIN}:${DOCKER_REGISTRY_PASSWORD} -L -X GET 'https://dot-portal.de.pri.o2.com/service/rest/v1/search/assets/download?repository=MDOI-release&group=mdoi&name=mdoi&maven.extension=war' --output 'blueplanet-inventory-ui.war' 
    - ls -al 
    - kubectl -n tefde-mdoi-gke-dev-2-bpimdoi-namespace cp ./blueplanet-inventory-rest.war web-0:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
    - kubectl -n tefde-mdoi-gke-dev-2-bpimdoi-namespace cp ./blueplanet-inventory-rest.war web-1:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
    - kubectl -n tefde-mdoi-gke-dev-2-bpimdoi-namespace cp ./blueplanet-inventory-rest.war web-2:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
  after_script:
   - echo "DORA After Deployments Details To Be Published as a DeployReady Event"
    ###############################################################################  
   - *global_extract_commit_message
    # Run event script for STARTED
   - |
        STATUS=${CI_JOB_STATUS}
        echo "Detected job status: ${STATUS}"
        export EXTRA_ARGS="${STATUS} ${CI_PIPELINE_IID} DEV2 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
   - *global_trigger_eventDeployReady_script
  rules:
    - if: $CI_COMMIT_BRANCH =~ /^(develop)$/
  allow_failure: false
  when: manual 
  tags:
    - ${gitlab_dev_ce_runner}

# deploy_test:
#   stage: deploy_test
#   image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
#   variables:
#     CLUSTER: tefde-mdoi-gke-cluster-test
#     ENVIRONMENT: ${CI_ENVIRONMENT_NAME}
#     NAMESPACE: ${CI_ENVIRONMENT_NAME}
#   environment:
#     name: ${HELM_PROJECT_NAME}-test
#   before_script:
#     - echo "$SERVICE_ACCOUNT_KEY_DEV" > tefde-gcp-mdoi-test-frontend.json
#     - gcloud auth activate-service-account project-sa@tefde-gcp-mdoi-test-frontend.iam.gserviceaccount.com --key-file=tefde-gcp-mdoi-test-frontend.json    
#     - gcloud container clusters get-credentials tefde-mdoi-gke-cluster-test --region europe-west3 --project tefde-gcp-mdoi-test-gke  
#   script:
#     - kubectl get pods -n tefde-mdoi-gke-test-bpimdoi-namespace |grep 'web'
#     - curl -u ${DOCKER_REGISTRY_LOGIN}:${DOCKER_REGISTRY_PASSWORD} -L -X GET 'https://dot-portal.de.pri.o2.com/service/rest/v1/search/assets/download?repository=MDOI-release&group=mdoi&name=mdoi&maven.extension=war' --output 'blueplanet-inventory-ui.war' 
#     - ls -al 
#     # - kubectl -n tefde-mdoi-gke-test-bpimdoi-namespace cp ./blueplanet-inventory-ui.war web-0:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-ui.war
#     # - kubectl -n tefde-mdoi-gke-test-bpimdoi-namespace cp ./blueplanet-inventory-ui.war web-1:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-ui.war
#     # - kubectl -n tefde-mdoi-gke-test-bpimdoi-namespace cp ./blueplanet-inventory-ui.war web-2:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-ui.war
#   rules:
#     - if: $CI_COMMIT_BRANCH =~ /^(release)$/
#   allow_failure: false
#   tags:
#     - ${gitlab_test_ce_runner}

deploy_test1:
  stage: deploy_test
  image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
  variables:
    CLUSTER: tefde-mdoi-gke-cluster-test-1
    ENVIRONMENT: ${CI_ENVIRONMENT_NAME}
    NAMESPACE: ${CI_ENVIRONMENT_NAME}
  environment:
    name: ${HELM_PROJECT_NAME}-test1
  before_script:
    - echo "$SERVICE_ACCOUNT_KEY_DEV" > tefde-gcp-mdoi-test-frontend.json
    - gcloud auth activate-service-account project-sa@tefde-gcp-mdoi-test-frontend.iam.gserviceaccount.com --key-file=tefde-gcp-mdoi-test-frontend.json    
    - gcloud container clusters get-credentials tefde-mdoi-gke-cluster-test-1 --region europe-west3 --project tefde-gcp-mdoi-test-gke
    - echo "DORA Before Deployments Details To Be Published as a DeployReady Event"
    - *global_extract_commit_message
    # Run event script for STARTED
    - |
        export EXTRA_ARGS="started ${CI_PIPELINE_IID} TEST1 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
    - *global_trigger_eventDeployReady_script  
  script:
    - kubectl get pods -n tefde-mdoi-gke-test-1-bpimdoi-namespace |grep 'web'
    - curl -u ${DOCKER_REGISTRY_LOGIN}:${DOCKER_REGISTRY_PASSWORD} -L -X GET 'https://dot-portal.de.pri.o2.com/service/rest/v1/search/assets/download?repository=MDOI-release&group=mdoi&name=mdoi&maven.extension=war' --output 'blueplanet-inventory-ui.war' 
    - ls -al 
    - kubectl -n tefde-mdoi-gke-test-1-bpimdoi-namespace cp ./blueplanet-inventory-rest.war web-0:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
    - kubectl -n tefde-mdoi-gke-test-1-bpimdoi-namespace cp ./blueplanet-inventory-rest.war web-1:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
    - kubectl -n tefde-mdoi-gke-test-1-bpimdoi-namespace cp ./blueplanet-inventory-rest.war web-2:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
  after_script:
   - echo "DORA After Deployments Details To Be Published as a DeployReady Event"
    ###############################################################################  
   - *global_extract_commit_message
    # Run event script for STARTED
   - |
        STATUS=${CI_JOB_STATUS}
        echo "Detected job status: ${STATUS}"
        export EXTRA_ARGS="${STATUS} ${CI_PIPELINE_IID} TEST1 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
   - *global_trigger_eventDeployReady_script
  rules:
    - if: $CI_COMMIT_BRANCH =~ /^(release)$/
  allow_failure: false
  when: manual
  tags:
    - ${gitlab_test1_ce_runner}

deploy_test2:
  stage: deploy_test
  image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
  variables:
    CLUSTER: tefde-mdoi-gke-cluster-test-2
    ENVIRONMENT: ${CI_ENVIRONMENT_NAME}
    NAMESPACE: ${CI_ENVIRONMENT_NAME}
  environment:
    name: ${HELM_PROJECT_NAME}-test-2
  before_script:
    - echo "$SERVICE_ACCOUNT_KEY_DEV" > tefde-gcp-mdoi-test-frontend.json
    - gcloud auth activate-service-account project-sa@tefde-gcp-mdoi-test-frontend.iam.gserviceaccount.com --key-file=tefde-gcp-mdoi-test-frontend.json    
    - gcloud container clusters get-credentials tefde-mdoi-gke-cluster-test-2 --region europe-west3 --project tefde-gcp-mdoi-test-gke
    - echo "DORA Before Deployments Details To Be Published as a DeployReady Event"
    - *global_extract_commit_message
    # Run event script for STARTED
    - |
        export EXTRA_ARGS="started ${CI_PIPELINE_IID} TEST2 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
    - *global_trigger_eventDeployReady_script   
  script:
    - kubectl get pods -n tefde-mdoi-gke-test-2-bpimdoi-namespace |grep 'web'
    - curl -u ${DOCKER_REGISTRY_LOGIN}:${DOCKER_REGISTRY_PASSWORD} -L -X GET 'https://dot-portal.de.pri.o2.com/service/rest/v1/search/assets/download?repository=MDOI-release&group=mdoi&name=mdoi&maven.extension=war' --output 'blueplanet-inventory-ui.war' 
    - ls -al 
    - kubectl -n tefde-mdoi-gke-test-2-bpimdoi-namespace cp ./blueplanet-inventory-rest.war web-0:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
    - kubectl -n tefde-mdoi-gke-test-2-bpimdoi-namespace cp ./blueplanet-inventory-rest.war web-1:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
    - kubectl -n tefde-mdoi-gke-test-2-bpimdoi-namespace cp ./blueplanet-inventory-rest.war web-2:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
  after_script:
   - echo "DORA After Deployments Details To Be Published as a DeployReady Event"
    ###############################################################################  
   - *global_extract_commit_message
    # Run event script for STARTED
   - |
        STATUS=${CI_JOB_STATUS}
        echo "Detected job status: ${STATUS}"
        export EXTRA_ARGS="${STATUS} ${CI_PIPELINE_IID} TEST2 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
   - *global_trigger_eventDeployReady_script
  rules:
    - if: $CI_COMMIT_BRANCH =~ /^(release)$/
  allow_failure: false
  when: manual
  tags:
    - ${gitlab_test1_ce_runner}

deploy_test3:
  stage: deploy_test
  image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
  variables:
    CLUSTER: tefde-mdoi-gke-cluster-test-3
    ENVIRONMENT: ${CI_ENVIRONMENT_NAME}
    NAMESPACE: ${CI_ENVIRONMENT_NAME}
  environment:
    name: ${HELM_PROJECT_NAME}-test-3
  before_script:
    - echo "$SERVICE_ACCOUNT_KEY_DEV" > tefde-gcp-mdoi-test-frontend.json
    - gcloud auth activate-service-account project-sa@tefde-gcp-mdoi-test-frontend.iam.gserviceaccount.com --key-file=tefde-gcp-mdoi-test-frontend.json    
    - gcloud container clusters get-credentials tefde-mdoi-gke-cluster-test-3 --region europe-west3 --project tefde-gcp-mdoi-test-gke
    - echo "DORA Before Deployments Details To Be Published as a DeployReady Event"
    - *global_extract_commit_message
    # Run event script for STARTED
    - |
        export EXTRA_ARGS="started ${CI_PIPELINE_IID} TEST3 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
    - *global_trigger_eventDeployReady_script   
  script:
    - kubectl get pods -n tefde-mdoi-gke-test-3-bpimdoi-namespace |grep 'web'
    - curl -u ${DOCKER_REGISTRY_LOGIN}:${DOCKER_REGISTRY_PASSWORD} -L -X GET 'https://dot-portal.de.pri.o2.com/service/rest/v1/search/assets/download?repository=MDOI-release&group=mdoi&name=mdoi&maven.extension=war' --output 'blueplanet-inventory-ui.war' 
    - ls -al 
    - kubectl -n tefde-mdoi-gke-test-3-bpimdoi-namespace cp ./blueplanet-inventory-rest.war web-0:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
    - kubectl -n tefde-mdoi-gke-test-3-bpimdoi-namespace cp ./blueplanet-inventory-rest.war web-1:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
    - kubectl -n tefde-mdoi-gke-test-3-bpimdoi-namespace cp ./blueplanet-inventory-rest.war web-2:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
  after_script:
   - echo "DORA After Deployments Details To Be Published as a DeployReady Event"
    ###############################################################################  
   - *global_extract_commit_message
    # Run event script for STARTED
   - |
        STATUS=${CI_JOB_STATUS}
        echo "Detected job status: ${STATUS}"
        export EXTRA_ARGS="${STATUS} ${CI_PIPELINE_IID} TEST3 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
   - *global_trigger_eventDeployReady_script
  rules:
    - if: $CI_COMMIT_BRANCH =~ /^(release)$/
  allow_failure: false
  when: manual
  tags:
    - ${gitlab_test1_ce_runner}

deploy_test4:
  stage: deploy_test
  image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
  variables:
    CLUSTER: tefde-mdoi-gke-cluster-test-4
    ENVIRONMENT: ${CI_ENVIRONMENT_NAME}
    NAMESPACE: ${CI_ENVIRONMENT_NAME}
  environment:
    name: ${HELM_PROJECT_NAME}-test-4
  before_script:
    - echo "$SERVICE_ACCOUNT_KEY_DEV" > tefde-gcp-mdoi-test-frontend.json
    - gcloud auth activate-service-account project-sa@tefde-gcp-mdoi-test-frontend.iam.gserviceaccount.com --key-file=tefde-gcp-mdoi-test-frontend.json    
    - gcloud container clusters get-credentials tefde-mdoi-gke-cluster-test-4 --region europe-west3 --project tefde-gcp-mdoi-test-gke
    - echo "DORA Before Deployments Details To Be Published as a DeployReady Event"
    - *global_extract_commit_message
    # Run event script for STARTED
    - |
        export EXTRA_ARGS="started ${CI_PIPELINE_IID} TEST4 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
    - *global_trigger_eventDeployReady_script  
  script:
    - kubectl get pods -n tefde-mdoi-gke-test-4-bpimdoi-namespace |grep 'web'
    - curl -u ${DOCKER_REGISTRY_LOGIN}:${DOCKER_REGISTRY_PASSWORD} -L -X GET 'https://dot-portal.de.pri.o2.com/service/rest/v1/search/assets/download?repository=MDOI-release&group=mdoi&name=mdoi&maven.extension=war' --output 'blueplanet-inventory-ui.war' 
    - ls -al 
    - kubectl -n tefde-mdoi-gke-test-4-bpimdoi-namespace cp ./blueplanet-inventory-rest.war web-0:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
    - kubectl -n tefde-mdoi-gke-test-4-bpimdoi-namespace cp ./blueplanet-inventory-rest.war web-1:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
    - kubectl -n tefde-mdoi-gke-test-4-bpimdoi-namespace cp ./blueplanet-inventory-rest.war web-2:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
  after_script:
   - echo "DORA After Deployments Details To Be Published as a DeployReady Event"
    ###############################################################################  
   - *global_extract_commit_message
    # Run event script for STARTED
   - |
        STATUS=${CI_JOB_STATUS}
        echo "Detected job status: ${STATUS}"
        export EXTRA_ARGS="${STATUS} ${CI_PIPELINE_IID} TEST4 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
   - *global_trigger_eventDeployReady_script
  rules:
    - if: $CI_COMMIT_BRANCH =~ /^(release)$/
  allow_failure: false
  when: manual
  tags:
    - ${gitlab_test1_ce_runner}

deploy_preprod:
  stage: deploy_preprod
  image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
  variables:
    CLUSTER: tefde-mdoi-gke-cluster-preprod-1
    ENVIRONMENT: ${CI_ENVIRONMENT_NAME}
    NAMESPACE: ${CI_ENVIRONMENT_NAME}
  environment:
    name: ${HELM_PROJECT_NAME}-preprod-1
  before_script:
    - echo "$SERVICE_ACCOUNT_KEY_DEV" > tefde-gcp-mdoi-test-frontend.json
    - gcloud auth activate-service-account project-sa@tefde-gcp-mdoi-test-frontend.iam.gserviceaccount.com --key-file=tefde-gcp-mdoi-test-frontend.json    
    - gcloud container clusters get-credentials tefde-mdoi-gke-cluster-test --region europe-west3 --project tefde-gcp-mdoi-test-gke
    - echo "DORA Before Deployments Details To Be Published as a DeployReady Event"
    - *global_extract_commit_message
    # Run event script for STARTED
    - |
        export EXTRA_ARGS="started ${CI_PIPELINE_IID} PREPROD ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
    - *global_trigger_eventDeployReady_script  
  script:
    - kubectl get pods -n tefde-mdoi-gke-preprod-1-bpimdoi-namespace |grep 'web'
    - curl -u ${DOCKER_REGISTRY_LOGIN}:${DOCKER_REGISTRY_PASSWORD} -L -X GET 'https://dot-portal.de.pri.o2.com/service/rest/v1/search/assets/download?repository=MDOI-release&group=mdoi&name=mdoi&maven.extension=war' --output 'blueplanet-inventory-ui.war' 
    - ls -al 
    - kubectl -n tefde-mdoi-gke-preprod-1-bpimdoi-namespace cp ./blueplanet-inventory-rest.war web-0:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
    - kubectl -n tefde-mdoi-gke-preprod-1-bpimdoi-namespace cp ./blueplanet-inventory-rest.war web-1:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
    - kubectl -n tefde-mdoi-gke-preprod-1-bpimdoi-namespace cp ./blueplanet-inventory-rest.war web-2:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
  after_script:
   - echo "DORA After Deployments Details To Be Published as a DeployReady Event"
    ###############################################################################  
   - *global_extract_commit_message
    # Run event script for STARTED
   - |
        STATUS=${CI_JOB_STATUS}
        echo "Detected job status: ${STATUS}"
        export EXTRA_ARGS="${STATUS} ${CI_PIPELINE_IID} PREPROD ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
   - *global_trigger_eventDeployReady_script
  rules:
    # - if: $CI_COMMIT_BRANCH =~ /^(release)$/
    - if: $CI_COMMIT_TAG
  allow_failure: false
  when: manual
  tags:
    - ${gitlab_preprod1_ce_runner}

deploy_prod:
  stage: deploy_prod
  image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
  variables:
    CLUSTER: tefde-mdoi-gke-cluster-prod-1
    ENVIRONMENT: ${CI_ENVIRONMENT_NAME}
    NAMESPACE: ${CI_ENVIRONMENT_NAME}
  environment:
    name: ${HELM_PROJECT_NAME}-prod
  before_script:
    - echo "$SERVICE_ACCOUNT_KEY_DEV" > tefde-gcp-mdoi-prod-frontend.json
    - gcloud auth activate-service-account project-sa@tefde-gcp-mdoi-prod-frontend.iam.gserviceaccount.com --key-file=tefde-gcp-mdoi-prod-frontend.json    
    - gcloud container clusters get-credentials tefde-mdoi-gke-cluster-prod-1 --region europe-west3 --project tefde-gcp-mdoi-prod-gke
    - echo "DORA Before Deployments Details To Be Published as a DeployReady Event"
    ################################################################################
    - *global_extract_commit_message
    # Run event script for STARTED
    - |
        export EXTRA_ARGS="started ${CI_PIPELINE_IID} PROD ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
    - *global_trigger_eventDeployReady_script  
  script:
    - kubectl get pods -n tefde-mdoi-gke-prod-bpimdoi-namespace |grep 'web'
    - curl -u ${DOCKER_REGISTRY_LOGIN}:${DOCKER_REGISTRY_PASSWORD} -L -X GET 'https://dot-portal.de.pri.o2.com/service/rest/v1/search/assets/download?repository=MDOI-release&group=mdoi&name=mdoi&maven.extension=war' --output 'blueplanet-inventory-ui.war' 
    - ls -al 
    - kubectl -n tefde-mdoi-gke-prod-bpimdoi-namespace cp ./blueplanet-inventory-rest.war web-0:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
    - kubectl -n tefde-mdoi-gke-prod-bpimdoi-namespace cp ./blueplanet-inventory-rest.war web-1:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
    - kubectl -n tefde-mdoi-gke-prod-bpimdoi-namespace cp ./blueplanet-inventory-rest.war web-2:/bp2/data/web_process/cust/deployment/webapps/blueplanet-inventory-rest.war
  after_script:
   - echo "DORA After Deployments Details To Be Published as a DeployReady Event"
    ###############################################################################  
   - *global_extract_commit_message
    # Run event script for STARTED
   - |
        STATUS=${CI_JOB_STATUS}
        echo "Detected job status: ${STATUS}"
        export EXTRA_ARGS="${STATUS} ${CI_PIPELINE_IID} PROD ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
   - *global_trigger_eventDeployReady_script
  rules:
    - if: $CI_COMMIT_TAG
  allow_failure: false
  tags:
    - ${gitlab_prod1_ce_runner}

############################################################################################################

gitlab-ci-java-template-drop.yml====================================

variables:
  IMAGE: "$DOCKER_REGISTRY_URL/mdoi/${CI_PROJECT_NAME}/${CI_COMMIT_BRANCH}"
  GIT_STRATEGY: clone
  DOCKER_HOST: tcp://localhost:2375
  # DOCKER_HOST: tcp://docker:2375
  DOCKER_TLS_CERTDIR: ""

services:
  - docker:19.03.12-dind

stages:
  - CodeReadySanity
  - init
  - build
  - EventCodeReady
  - KIUWAN_SCAN
  - test
  - deploy_dev
  - deploy_test
  - deploy_preprod
  - deploy_prod


.global_extract_commit_message: &global_extract_commit_message
  - |
    commit_message=""
    regex="${DORA_REGEX}"
    if git log origin/$CI_MERGE_REQUEST_SOURCE_BRANCH_NAME >/dev/null 2>&1; then
      echo "✅ Found logs for source branch: $CI_MERGE_REQUEST_SOURCE_BRANCH_NAME"
      commit_message=$(git log -1 --pretty=%B origin/$CI_MERGE_REQUEST_SOURCE_BRANCH_NAME)
    elif [[ -n "$CI_COMMIT_MESSAGE" ]]; then
      commit_message="$CI_COMMIT_MESSAGE"
    elif [[ -n "$CI_MERGE_REQUEST_TITLE" ]]; then
      commit_message="$CI_MERGE_REQUEST_TITLE"
    else
      echo "❌ Naming convention failed."
      exit 1
    fi
    echo "📘 Final commit message:"
    echo "$commit_message"    
    # 1️⃣ Try regex-based extraction (correct & safe)
    TICKETNUMBER=$(echo "${commit_message}" | grep -oE "${regex}" | head -n1)
    # 2️⃣ Fallback to legacy behavior if regex not found
    if [[ -z "$TICKETNUMBER" ]]; then
      echo "⚠️ Regex not found, falling back to legacy extraction"
      TICKETNUMBER=$(echo "${commit_message}" | head -n1 | awk -F':' '{print $1}')
    fi
    # 3️⃣ Final safety: strip whitespace & newlines
    TICKETNUMBER=$(echo "$TICKETNUMBER" | tr -d '\r\n' | xargs)
    export TICKETNUMBER
    echo "📌 Ticket Number: $TICKETNUMBER"


# Global eventCodeReady script execution
.global_trigger_eventCodeReady_script: &global_trigger_eventCodeReady_script
  - |
    curl -o eventCodeReady.sh ${DORA_GITURL}/eventCodeReady.sh
    sed -i 's/\r$//' eventCodeReady.sh
    chmod +x eventCodeReady.sh
    echo "▶ Executing eventCodeReady script..."
    echo "${CI_PROJECT_NAME}"
    echo "${CI_PROJECT_ID}"
    echo "${ICT_BASE64_TOKEN}"
    echo "${TICKETNUMBER}"
    ./eventCodeReady.sh "${CI_PROJECT_TITLE}" "${CI_PROJECT_ID}" "${ICT_BASE64_TOKEN}" "${TICKETNUMBER}"



# Global eventDeployReady script execution
.global_trigger_eventDeployReady_script: &global_trigger_eventDeployReady_script
  - |
    curl -o eventDeployReady.sh ${DORA_GITURL}/eventDeployReady.sh
    sed -i 's/\r$//' eventDeployReady.sh
    chmod +x eventDeployReady.sh
    echo "▶ Executing eventDeployReady script..."
    echo "${CI_PROJECT_NAME}"
    echo "${CI_PROJECT_ID}"
    echo "${ICT_BASE64_TOKEN}"
    echo "${TICKETNUMBER}"
    ./eventDeployReady.sh "${CI_PROJECT_TITLE}" "${CI_PROJECT_ID}" "${ICT_BASE64_TOKEN}" "${TICKETNUMBER}" $EXTRA_ARGS


######################################
#        JOB: CodeReadySanity
######################################
CodeReadySanity:
  stage: CodeReadySanity
  variables:
    DORA_REGEX: '${COMMIT_RULE}'
    DORA_EXAMPLE: "MCPQC-1234:Feature:Feature XYZ implemented"
    DORA_GUIDE: "[Feature ID]:[Type of ticket]:[team internal message]"
    GIT_STRATEGY: none
  script:
    - *global_extract_commit_message
  only:
       - merge_requests
  allow_failure: true
  tags:
    - ${gitlab_dev_k8s_runner}
  

######################################
#        JOB: EventCodeReady
######################################
EventCodeReady:
  stage: EventCodeReady
  script:
    - *global_extract_commit_message
    - echo ${TICKET_NUMBER}
    - apt-get update && apt-get install -y curl
    - *global_trigger_eventCodeReady_script
  allow_failure: true
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event" && $CI_MERGE_REQUEST_TARGET_BRANCH_NAME =~ /(?i)^develop$/'
  tags:
     - ${gitlab_dev_k8s_runner}




set_defect_dojo_flag:
  stage: init
  tags:
    - mdoi-dev-k8s-runner
  script:
    - |
      if [[ "$CI_COMMIT_BRANCH" == "release" ]]; then
        echo "PREVENT_IMPORT_TO_DEFECT_DOJO=false" >> variables.env
      else
        echo "PREVENT_IMPORT_TO_DEFECT_DOJO=true" >> variables.env
      fi
  artifacts:
    reports:
      dotenv: variables.env


include:
  - project: 'ssdlc/pipeline-abstraction'
    ref: 'v2.4.3'
    file: '/templates/code-scan/template.yml'
    inputs:
      job_name: "KIUWAN_SCAN"
      prodsec_image_tag: "v2.4.3"
      job_tag: "mdoi-dev-k8s-runner"
      job_stage: "KIUWAN_SCAN"
      job_allow_failure: "true"
      kiuwan_appname: "MDOI-U-1790"
      kiuwan_username: "tu-MDOI-U-1790"
      kiuwan_password: "7Asrm4XVgWkr"
      kiuwan_label: "${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}${CI_COMMIT_TAG}-${CI_PIPELINE_IID}${KIUWAN_LABEL}"
      app_name_defect_dojo: "U-1790-MDOI"
      use_bc_proxy: "true"
      verbose: ""
      job_rule: '$CI_COMMIT_BRANCH || $CI_COMMIT_TAG'
      prevent_import_to_defect_dojo: "${PREVENT_IMPORT_TO_DEFECT_DOJO}"
      exclude_pattern: "**/src/test/**,**/__MACOSX/**,**/*.min.js,**/*.Designer.vb,**/*.designer.vb,**/*Reference.vb,**/*Service.vb,**/*Silverlight.vb,**/*.Designer.cs,**/*.designer.cs,**/*Reference.cs,**/*Service.cs,**/*Silverlight.cs,**/.*,**/Pods/BuildHeaders/**/*.h,**/Pods/Headers/**/*.h,**/node_modules/**,**/bower_components/**,**/target/**,**/bin/**,**/obj/**,**/dist/**,**/lib/**,**/*.html,**/*.htm,**/*.xhtml"


  - project: 'ssdlc/pipeline-abstraction'
    ref: "master"
    file: '/templates/image-scan/template.yml'
    inputs:
      images: $DOCKER_REGISTRY_URL/mdoi/${CI_PROJECT_NAME}/${CI_COMMIT_BRANCH}:latest
      ignored_findings: ""
      app_name_defect_dojo: "U-1790-MDOI"
      nexus_docker_url: docker-snapshots.dot-portal.de.pri.o2.com
      nexus_token_name: deployment_mdoi
      nexus_token_pass: deploymdoi
      job_name: "container_scanning"
      job_tag: "mdoi-dev-k8s-runner"
      job_stage: "test"
      job_allow_failure: "true"
      job_rule: '$CI_COMMIT_BRANCH'
      custom_image_name: "${CI_PROJECT_NAME}/${CI_COMMIT_BRANCH}"
      prevent_import_to_defect_dojo: "${PREVENT_IMPORT_TO_DEFECT_DOJO}"
      prodsec_image_tag: "latest"
      use_bc_proxy: "true"
      verbose: "--verbose"


  - project: 'ssdlc/pipeline-abstraction'
    ref: "master"
    file: '/templates/image-scan/template.yml'
    inputs:
      images: $DOCKER_REGISTRY_URL/mdoi/${CI_PROJECT_NAME}/master:latest
      ignored_findings: ""
      app_name_defect_dojo: "U-1790-MDOI"
      nexus_docker_url: docker-snapshots.dot-portal.de.pri.o2.com
      nexus_token_name: deployment_mdoi
      nexus_token_pass: deploymdoi
      job_name: "Twistcli_container_scanning"
      job_tag: "mdoi-dev-k8s-runner"
      job_stage: "test"
      job_allow_failure: "true"
      job_rule: '$CI_COMMIT_TAG'
      custom_image_name: "${CI_PROJECT_NAME}/${CI_COMMIT_TAG}"
      prevent_import_to_defect_dojo: "${PREVENT_IMPORT_TO_DEFECT_DOJO}"
      prodsec_image_tag: "latest"
      use_bc_proxy: "true"
      verbose: "--verbose"

############################################################################################################
# Build docker image
build_artifact:
  stage: build
  image: $DOCKER_REGISTRY_URL/docker:24.0.9
  variables:
    BUILD_NUMBER: ${CI_PIPELINE_IID}
    BUILD_URL: ${CI_PIPELINE_URL}
    BUILD_TAG: ${CI_JOB_NAME}-${CI_PIPELINE_IID}
    GIT_HASH: ${CI_COMMIT_SHA}
  script:
    - apk add git
    - export GIT_COMMIT_LOG=$(git log --no-merges --pretty=format:"%h %<(40)%cD %<(25)%an %s" -n100)
    - echo $GIT_COMMIT_LOG
    - export BUILD_TIMESTAMP=$(date -u)
    - echo "$BUILD_TIMESTAMP"
    - env | sort
    - docker login -u ${DOCKER_REGISTRY_LOGIN} -p ${DOCKER_REGISTRY_PASSWORD} ${DOCKER_REGISTRY_URL}
    - docker build --build-arg HTTP_PROXY=http://10.169.127.8:8080 --build-arg HTTPS_PROXY=http://10.169.127.8:8080 --build-arg BUILD_NUMBER=${BUILD_NUMBER} --build-arg BUILD_URL=${BUILD_URL} --build-arg BUILD_TAG=${BUILD_TAG} --build-arg BUILD_TIMESTAMP="$BUILD_TIMESTAMP" --build-arg GIT_HASH=${GIT_HASH} --build-arg GIT_COMMIT_LOG="$GIT_COMMIT_LOG" -t ${IMAGE}:${CI_PIPELINE_IID} -t ${IMAGE}:latest .
    - echo ${IMAGE}:${CI_PIPELINE_IID}
    - docker push ${IMAGE}:${CI_PIPELINE_IID}
    - docker push ${IMAGE}:latest
  rules:
    # - if: $CI_COMMIT_BRANCH =~ /^(develop|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/ || ($CI_COMMIT_BRANCH =~ /^(master|release)$/ && $CI_COMMIT_TAG)
    - if: $CI_COMMIT_BRANCH =~ /^(develop|master|release|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/
  allow_failure: false
  tags:
    - ${gitlab_dev_k8s_runner}

build_tag:
  stage: build
  image: $DOCKER_REGISTRY_URL/docker:24.0.9
  variables:
    DOCKER_IMAGE: "$DOCKER_REGISTRY_URL/mdoi/${CI_PROJECT_NAME}/master"
    BUILD_NUMBER: ${CI_PIPELINE_IID}
    BUILD_URL: ${CI_PIPELINE_URL}
    BUILD_TAG: ${CI_JOB_NAME}-${CI_PIPELINE_IID}
    GIT_HASH: ${CI_COMMIT_SHA}
  script:
    - apk add git
    - export GIT_COMMIT_LOG=$(git log --no-merges --pretty=format:"%h %<(40)%cD %<(25)%an %s" -n100)
    - echo $GIT_COMMIT_LOG
    - export BUILD_TIMESTAMP=$(date -u)
    - echo "$BUILD_TIMESTAMP"
    - env | sort
    - docker login -u ${DOCKER_REGISTRY_LOGIN} -p ${DOCKER_REGISTRY_PASSWORD} ${DOCKER_REGISTRY_URL}
    - docker build --build-arg HTTP_PROXY=http://10.169.127.8:8080 --build-arg HTTPS_PROXY=http://10.169.127.8:8080 --build-arg BUILD_NUMBER=${BUILD_NUMBER} --build-arg BUILD_URL=${BUILD_URL} --build-arg BUILD_TAG=${BUILD_TAG} --build-arg BUILD_TIMESTAMP="$BUILD_TIMESTAMP" --build-arg GIT_HASH=${GIT_HASH} --build-arg GIT_COMMIT_LOG="$GIT_COMMIT_LOG" -t ${DOCKER_IMAGE}:${CI_COMMIT_TAG} -t ${DOCKER_IMAGE}:latest .
    - echo ${IMAGE}:${CI_COMMIT_TAG}
    - docker push ${DOCKER_IMAGE}:${CI_COMMIT_TAG}
    - docker push ${DOCKER_IMAGE}:latest
  rules:
    # - if: $CI_COMMIT_BRANCH =~ /^(develop|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/ || ($CI_COMMIT_BRANCH =~ /^(master|release)$/ && $CI_COMMIT_TAG)
    - if: $CI_COMMIT_TAG
  allow_failure: false
  tags:
    - ${gitlab_dev_k8s_runner}
#End of build dtage
############################################################################################################
sonarqube-check:
  stage: test
  tags:
    - ${gitlab_dev_k8s_runner}
  image:
    name: $DOCKER_REGISTRY_URL/maven:3.9.3-eclipse-temurin-17
    entrypoint: [""]
  variables:
    SONAR_USER_HOME: "${CI_PROJECT_DIR}/.sonar"  # Defines the location of the analysis task cache
    GIT_DEPTH: "0"  # Tells git to fetch all the branches of the project, required by the analysis task
  cache:
    key: "${CI_JOB_NAME}"
    paths:
      - .sonar/cache
  script:
    - mvn -s m2_config/settings.xml verify sonar:sonar -Dsonar.qualitygate.wait=true -Dsonar.host.url=$SONAR_SERVER -Dsonar.token=$SONAR_TOKEN
    # - mvn -s configs/settings.xml verify sonar:sonar -Dsonar.qualitygate.wait=true 
  allow_failure: true
  rules:
#    - if: $CI_COMMIT_BRANCH =~ /^(develop|release|master|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/ || $CI_COMMIT_TAG
    - if: $CI_COMMIT_BRANCH =~ /^(develop|release|master|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/
############################################################################################################
# kiuwan-bl-analysis:
#   stage: test
#   tags:
#     - ${gitlab_dev_k8s_runner}
#   image:
#     name: $DOCKER_REGISTRY_URL/mdoi/kla:latest
#   rules:
#     - if: $CI_COMMIT_BRANCH =~ /^(develop|release|master|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/ || $CI_COMMIT_TAG
#   script:
#     # Run the scan
#     - /usr/KiuwanLocalAnalyzer/bin/agent.sh -n MDOI-U-1790 -s $CI_PROJECT_DIR -l "${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}-${CI_PIPELINE_IID}" -c --user ${KIUWAN_USER} --pass ${KIUWAN_PASSWD} --wait-for-results --change-request "${CI_PROJECT_NAME}"
#     # Store the exit code in a variable
#     - status=$?
#     # run the promotion
#     - echo "running promotion..."
#     - /usr/KiuwanLocalAnalyzer/bin/agent.sh --promote-to-baseline -n MDOI-U-1790 -l "${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}-${CI_PIPELINE_IID}" --user ${KIUWAN_USER} --pass ${KIUWAN_PASSWD} -pbl "Promoted ${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}-${CI_PIPELINE_IID}" --change-request "${CI_PROJECT_NAME}"
#     - echo $status
#     # and exit with the scan return code in order to let the pipeline fail or not
#     - exit $status    
#   allow_failure: true
# ############################################################################################################
# #Container Scanning stages
# container_scanning:
#   stage: test
#   image:
#     name: $DOCKER_REGISTRY_URL/aquasec/trivy:0.57.1
#     entrypoint: [""]
#   variables:
#     GIT_STRATEGY: none
#     TRIVY_USERNAME: "$CI_REGISTRY_USER"
#     TRIVY_PASSWORD: "$CI_REGISTRY_PASSWORD"
#     TRIVY_AUTH_URL: "$CI_REGISTRY"
#     # FULL_IMAGE_NAME: $IMAGE:latest
#     FULL_IMAGE_NAME: $DOCKER_REGISTRY_URL/mdoi/${CI_PROJECT_NAME}/${CI_COMMIT_BRANCH}:latest
#   script:
#     - env | sort
#     - trivy --version
#     # cache cleanup is needed when scanning images with the same tags, it does not remove the database
#     #- time trivy image --clear-cache
#     - time trivy clean --scan-cache
#     # update vulnerabilities db
#     - time trivy image --download-db-only --no-progress --cache-dir .trivycache/
#     # Builds report and puts it in the default workdir $CI_PROJECT_DIR, so `artifacts:` can take it from there
#     - time trivy image --exit-code 0 --cache-dir .trivycache/ --no-progress --format template --template "@/contrib/gitlab.tpl"
#       --output "$CI_PROJECT_DIR/U1790-"${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}-${CI_PIPELINE_IID}"-container-scanning-report.json" "$FULL_IMAGE_NAME"
#     # Prints full report
#     - time trivy image --exit-code 0 --cache-dir .trivycache/ --no-progress "$FULL_IMAGE_NAME"
#     - pwd
#     - ls -la
#     # Fail on critical vulnerabilities
#     # - time trivy image --exit-code 1 --cache-dir .trivycache/ --severity CRITICAL --no-progress "$FULL_IMAGE_NAME"
#     # - export SMTPHOST=mailrelay.de.pri.o2.com
#     # - echo "Subject:Trivy Report of U1790-${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}-${CI_PIPELINE_IID}" | cat  - "U1790-"${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}-${CI_PIPELINE_IID}"-container-scanning-report.json" | sendmail -v -f sudheera.rao.external@telefonica.com appsec@telefonica.com
#   cache:
#     paths:
#       - .trivycache/
#   # Enables https://docs.gitlab.com/ee/user/application_security/container_scanning/ (Container Scanning report is available on GitLab EE Ultimate or GitLab.com Gold)
#   artifacts:
#     when: always
#     paths:
#       - $CI_PROJECT_DIR/U1790-${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}-${CI_PIPELINE_IID}-container-scanning-report.json
#   rules:
#     - if: $CI_COMMIT_BRANCH =~ /^(develop|release|master|feature-.*|hotfix-.*|bugfix-.*|release-.*)$/
#   tags:
#     - ${gitlab_dev_k8s_runner}
#   allow_failure: true 

# Perform container_scanning using Trivy Aqua
#Trivy_container_scanning:
#  stage: test
#  image:
#    name: $DOCKER_REGISTRY_URL/aquasec/trivy:0.57.1
#    entrypoint: [""]
#  variables:
#    GIT_STRATEGY: none
#    TRIVY_USERNAME: "$CI_REGISTRY_USER"
#    TRIVY_PASSWORD: "$CI_REGISTRY_PASSWORD"
#    TRIVY_AUTH_URL: "$CI_REGISTRY"
#    # FULL_IMAGE_NAME: $IMAGE:latest
#    FULL_IMAGE_NAME: $DOCKER_REGISTRY_URL/mdoi/${CI_PROJECT_NAME}/master:latest
#  script:
#    - env | sort
#    - trivy --version
#    # cache cleanup is needed when scanning images with the same tags, it does not remove the database
#    #- time trivy image --clear-cache
#    - time trivy clean --scan-cache
#    # update vulnerabilities db
#    - time trivy image --download-db-only --no-progress --cache-dir .trivycache/
#    # Builds report and puts it in the default workdir $CI_PROJECT_DIR, so `artifacts:` can take it from there
#    - time trivy image --exit-code 0 --cache-dir .trivycache/ --no-progress --format template --template "@/contrib/gitlab.tpl"
#      --output "$CI_PROJECT_DIR/U1790-"${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}-${CI_PIPELINE_IID}"-container-scanning-report.json" "$FULL_IMAGE_NAME"
#    # Prints full report
#    - time trivy image --exit-code 0 --cache-dir .trivycache/ --no-progress "$FULL_IMAGE_NAME"
#    - pwd
#    - ls -la
#    # Fail on critical vulnerabilities
#    # - time trivy image --exit-code 1 --cache-dir .trivycache/ --severity CRITICAL --no-progress "$FULL_IMAGE_NAME"
#    # - export SMTPHOST=mailrelay.de.pri.o2.com
#    # - echo "Subject:Trivy Report of U1790-${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}-${CI_PIPELINE_IID}" | cat  - "U1790-"${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}-${CI_PIPELINE_IID}"-container-scanning-report.json" | sendmail -v -f sudheera.rao.external@telefonica.com appsec@telefonica.com
#  cache:
#    paths:
#      - .trivycache/
#  # Enables https://docs.gitlab.com/ee/user/application_security/container_scanning/ (Container Scanning report is available on GitLab EE Ultimate or GitLab.com Gold)
#  artifacts:
#    when: always
#    paths:
#      - $CI_PROJECT_DIR/U1790-${CI_PROJECT_NAME}-${CI_COMMIT_BRANCH}-${CI_PIPELINE_IID}-container-scanning-report.json
#  rules:
#    - if: $CI_COMMIT_TAG
#  tags:
#    - ${gitlab_dev_k8s_runner}
#  allow_failure: true  
#End of Container Scanning stages

############################################################################################################
# Deployment script for deploying to env dev from develop branch
deploy_dev1:
  stage: deploy_dev
  image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
  variables:
    CLUSTER: tefde-mdoi-gke-cluster-dev-1
    ENVIRONMENT: ${CI_ENVIRONMENT_NAME}
    GIT_REPO: ${HELM_PROJECT_NAME}
    NAMESPACE: ${CI_ENVIRONMENT_NAME}
  environment:
    name: ${HELM_PROJECT_NAME}-dev1
    url: https://${CI_ENVIRONMENT_NAME}.mdoi-dev.gcp.de.pri.o2.com
  before_script:
# Authenticate with GKE
    - echo "$SERVICE_ACCOUNT_KEY_DEV" > tefde-gcp-mdoi-dev-frontend.json
    - gcloud auth activate-service-account project-sa@tefde-gcp-mdoi-dev-frontend.iam.gserviceaccount.com --key-file=tefde-gcp-mdoi-dev-frontend.json    
    - gcloud container clusters get-credentials tefde-mdoi-gke-cluster-dev-1 --region europe-west3 --project tefde-gcp-mdoi-dev-gke
    - echo "DORA Before Deployments Details To Be Published as a DeployReady Event"
    ################################################################################
    - *global_extract_commit_message
    # Run event script for STARTED
    - |
        export EXTRA_ARGS="started ${CI_PIPELINE_IID} DEV1 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
    - *global_trigger_eventDeployReady_script   

  script:
    - env | sort
    - echo ${CI_ENVIRONMENT_NAME}
    - echo ${HELM_PROJECT_NAME}
    - export HELM_EXPERIMENTAL_OCI=1
    - export DEPLOYS=$(helm ls -n $NAMESPACE | grep ${CI_ENVIRONMENT_NAME} | wc -l)
    - helm ls -n $NAMESPACE
    - helm repo add ${CI_ENVIRONMENT_NAME} ${HELM_REGISTRY_SNAPSHOT} --username ${HELM_REPO_LOGIN} --password ${HELM_REPO_PASSWORD}
    - helm repo update
    - helm pull ${CI_ENVIRONMENT_NAME}/${HELM_PROJECT_NAME} --version=${DEVELOP_VERSION} --untar
    - ls -la ${HELM_PROJECT_NAME}
    - if [ ${DEPLOYS}  -eq 0 ]; then helm install ${CI_ENVIRONMENT_NAME} ${HELM_PROJECT_NAME}/ -f ${HELM_PROJECT_NAME}/values-dev1.yaml --set image.tag=${CI_PIPELINE_IID} -n $NAMESPACE --wait --timeout=300s; else helm upgrade ${CI_ENVIRONMENT_NAME} ${HELM_PROJECT_NAME}/ -f ${HELM_PROJECT_NAME}/values-dev1.yaml --set image.tag=${CI_PIPELINE_IID} -n $NAMESPACE --wait --timeout=300s; fi    
    - helm ls -n $NAMESPACE
    - kubectl get pods -n $NAMESPACE
  after_script:
      ################################################################################
    - echo "DORA After Deployments Details To Be Published as a DeployReady Event"
    ###############################################################################  
    - *global_extract_commit_message
    # Run event script for STARTED
    - |
        STATUS=${CI_JOB_STATUS}
        echo "Detected job status: ${STATUS}"
        export EXTRA_ARGS="${STATUS} ${CI_PIPELINE_IID} DEV1 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
    - *global_trigger_eventDeployReady_script

  rules:
    - if: $CI_COMMIT_BRANCH =~ /^(develop)$/
  allow_failure: true
  when: manual  
  tags:
    - ${gitlab_dev_ce_runner}    

deploy_dev2:
  stage: deploy_dev
  image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
  variables:
    CLUSTER: tefde-mdoi-gke-cluster-dev-2
    ENVIRONMENT: ${CI_ENVIRONMENT_NAME}
    GIT_REPO: ${HELM_PROJECT_NAME}
    NAMESPACE: ${CI_ENVIRONMENT_NAME}
  environment:
    name: ${HELM_PROJECT_NAME}-dev2
    url: https://${CI_ENVIRONMENT_NAME}.mdoi-dev.gcp.de.pri.o2.com
  before_script:
# Authenticate with GKE
    - echo "$SERVICE_ACCOUNT_KEY_DEV" > tefde-gcp-mdoi-dev-frontend.json
    - gcloud auth activate-service-account project-sa@tefde-gcp-mdoi-dev-frontend.iam.gserviceaccount.com --key-file=tefde-gcp-mdoi-dev-frontend.json    
    - gcloud container clusters get-credentials tefde-mdoi-gke-cluster-dev-2 --region europe-west3 --project tefde-gcp-mdoi-dev-gke
    - echo "DORA Before Deployments Details To Be Published as a DeployReady Event"
    ################################################################################
    - *global_extract_commit_message
    # Run event script for STARTED
    - |
        export EXTRA_ARGS="started ${CI_PIPELINE_IID} DEV2 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
    - *global_trigger_eventDeployReady_script   

  script:
    - env | sort
    - echo ${CI_ENVIRONMENT_NAME}
    - echo ${HELM_PROJECT_NAME}
    - export HELM_EXPERIMENTAL_OCI=1
    - export DEPLOYS=$(helm ls -n $NAMESPACE | grep ${CI_ENVIRONMENT_NAME} | wc -l)
    - helm ls -n $NAMESPACE
    - helm repo add ${CI_ENVIRONMENT_NAME} ${HELM_REGISTRY_SNAPSHOT} --username ${HELM_REPO_LOGIN} --password ${HELM_REPO_PASSWORD}
    - helm repo update
    - helm pull ${CI_ENVIRONMENT_NAME}/${HELM_PROJECT_NAME} --version=${DEVELOP_VERSION} --untar
    - ls -la ${HELM_PROJECT_NAME}
    - if [ ${DEPLOYS}  -eq 0 ]; then helm install ${CI_ENVIRONMENT_NAME} ${HELM_PROJECT_NAME}/ -f ${HELM_PROJECT_NAME}/values-dev2.yaml --set image.tag=${CI_PIPELINE_IID} -n $NAMESPACE --wait --timeout=300s; else helm upgrade ${CI_ENVIRONMENT_NAME} ${HELM_PROJECT_NAME}/ -f ${HELM_PROJECT_NAME}/values-dev2.yaml --set image.tag=${CI_PIPELINE_IID} -n $NAMESPACE --wait --timeout=300s; fi    
    - helm ls -n $NAMESPACE
    - kubectl get pods -n $NAMESPACE
  after_script:
   - echo "DORA After Deployments Details To Be Published as a DeployReady Event"
    ###############################################################################  
   - *global_extract_commit_message
    # Run event script for STARTED
   - |
        STATUS=${CI_JOB_STATUS}
        echo "Detected job status: ${STATUS}"
        export EXTRA_ARGS="${STATUS} ${CI_PIPELINE_IID} DEV2 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
   - *global_trigger_eventDeployReady_script


  rules:
    - if: $CI_COMMIT_BRANCH =~ /^(develop)$/
  allow_failure: true
  when: manual  
  tags:
    - ${gitlab_dev_ce_runner}    
############################################################################################################
# Deployment script for deploying to env test from release branch
deploy_test1:
  stage: deploy_test
  image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
  variables:
    CLUSTER: tefde-mdoi-gke-cluster-test-1
    ENVIRONMENT: ${CI_ENVIRONMENT_NAME}
    GIT_REPO: ${HELM_PROJECT_NAME}
    NAMESPACE: ${CI_ENVIRONMENT_NAME}
  environment:
    name: ${HELM_PROJECT_NAME}-test1
    url: https://${CI_ENVIRONMENT_NAME}.mdoi-test.gcp.de.pri.o2.com
  before_script:
# Authenticate with GKE
    - echo "$SERVICE_ACCOUNT_KEY_TEST" > tefde-gcp-mdoi-test-frontend.json
    - gcloud auth activate-service-account project-sa@tefde-gcp-mdoi-test-frontend.iam.gserviceaccount.com --key-file=tefde-gcp-mdoi-test-frontend.json    
    - gcloud container clusters get-credentials tefde-mdoi-gke-cluster-test-1 --region europe-west3 --project tefde-gcp-mdoi-test-gke
    - echo "DORA Before Deployments Details To Be Published as a DeployReady Event"
    - *global_extract_commit_message
    # Run event script for STARTED
    - |
        export EXTRA_ARGS="started ${CI_PIPELINE_IID} TEST1 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
    - *global_trigger_eventDeployReady_script  
  script:
    - env | sort
    - echo ${CI_ENVIRONMENT_NAME}
    - echo ${HELM_PROJECT_NAME}
    - export HELM_EXPERIMENTAL_OCI=1
    - export DEPLOYS=$(helm ls -n $NAMESPACE | grep ${CI_ENVIRONMENT_NAME} | wc -l)
    - helm ls -n $NAMESPACE
    - helm repo add ${CI_ENVIRONMENT_NAME} ${HELM_REGISTRY_STAGE} --username ${HELM_REPO_LOGIN} --password ${HELM_REPO_PASSWORD}
    - helm repo update
    - helm pull ${CI_ENVIRONMENT_NAME}/${HELM_PROJECT_NAME} --version=${RELEASE_VERSION} --untar
    - ls -la ${HELM_PROJECT_NAME}
    - if [ ${DEPLOYS}  -eq 0 ]; then helm install ${CI_ENVIRONMENT_NAME} ${HELM_PROJECT_NAME}/ -f ${HELM_PROJECT_NAME}/values-test1.yaml --set image.tag=${CI_PIPELINE_IID} -n $NAMESPACE --wait --timeout=300s; else helm upgrade ${CI_ENVIRONMENT_NAME} ${HELM_PROJECT_NAME}/ -f ${HELM_PROJECT_NAME}/values-test1.yaml --set image.tag=${CI_PIPELINE_IID} -n $NAMESPACE --wait --timeout=300s; fi    
    - helm ls -n $NAMESPACE
    - kubectl get pods -n $NAMESPACE
  after_script:
   - echo "DORA After Deployments Details To Be Published as a DeployReady Event"
    ###############################################################################  
   - *global_extract_commit_message
    # Run event script for STARTED
   - |
        STATUS=${CI_JOB_STATUS}
        echo "Detected job status: ${STATUS}"
        export EXTRA_ARGS="${STATUS} ${CI_PIPELINE_IID} TEST1 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
   - *global_trigger_eventDeployReady_script
  rules:
    - if: $CI_COMMIT_BRANCH =~ /^(release-.*|release)$/
  allow_failure: true
  when: manual
  tags:
    - ${gitlab_test1_ce_runner}

deploy_test2:
  stage: deploy_test
  image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
  variables:
    CLUSTER: tefde-mdoi-gke-cluster-test-2
    ENVIRONMENT: ${CI_ENVIRONMENT_NAME}
    GIT_REPO: ${HELM_PROJECT_NAME}
    NAMESPACE: ${CI_ENVIRONMENT_NAME}
  environment:
    name: ${HELM_PROJECT_NAME}-test2
    url: https://${CI_ENVIRONMENT_NAME}.mdoi-test.gcp.de.pri.o2.com
  before_script:
# Authenticate with GKE
    - echo "$SERVICE_ACCOUNT_KEY_TEST" > tefde-gcp-mdoi-test-frontend.json
    - gcloud auth activate-service-account project-sa@tefde-gcp-mdoi-test-frontend.iam.gserviceaccount.com --key-file=tefde-gcp-mdoi-test-frontend.json    
    - gcloud container clusters get-credentials tefde-mdoi-gke-cluster-test-2 --region europe-west3 --project tefde-gcp-mdoi-test-gke
    - echo "DORA Before Deployments Details To Be Published as a DeployReady Event"
    - *global_extract_commit_message
    # Run event script for STARTED
    - |
        export EXTRA_ARGS="started ${CI_PIPELINE_IID} TEST2 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
    - *global_trigger_eventDeployReady_script   
  script:
    - env | sort
    - echo ${CI_ENVIRONMENT_NAME}
    - echo ${HELM_PROJECT_NAME}
    - export HELM_EXPERIMENTAL_OCI=1
    - export DEPLOYS=$(helm ls -n $NAMESPACE | grep ${CI_ENVIRONMENT_NAME} | wc -l)
    - helm ls -n $NAMESPACE
    - helm repo add ${CI_ENVIRONMENT_NAME} ${HELM_REGISTRY_STAGE} --username ${HELM_REPO_LOGIN} --password ${HELM_REPO_PASSWORD}
    - helm repo update
    - helm pull ${CI_ENVIRONMENT_NAME}/${HELM_PROJECT_NAME} --version=${RELEASE_VERSION} --untar
    - ls -la ${HELM_PROJECT_NAME}
    - if [ ${DEPLOYS}  -eq 0 ]; then helm install ${CI_ENVIRONMENT_NAME} ${HELM_PROJECT_NAME}/ -f ${HELM_PROJECT_NAME}/values-test2.yaml --set image.tag=${CI_PIPELINE_IID} -n $NAMESPACE --wait --timeout=300s; else helm upgrade ${CI_ENVIRONMENT_NAME} ${HELM_PROJECT_NAME}/ -f ${HELM_PROJECT_NAME}/values-test2.yaml --set image.tag=${CI_PIPELINE_IID} -n $NAMESPACE --wait --timeout=300s; fi    
    - helm ls -n $NAMESPACE
    - kubectl get pods -n $NAMESPACE
  after_script:
   - echo "DORA After Deployments Details To Be Published as a DeployReady Event"
    ###############################################################################  
   - *global_extract_commit_message
    # Run event script for STARTED
   - |
        STATUS=${CI_JOB_STATUS}
        echo "Detected job status: ${STATUS}"
        export EXTRA_ARGS="${STATUS} ${CI_PIPELINE_IID} TEST2 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
   - *global_trigger_eventDeployReady_script
  rules:
    - if: $CI_COMMIT_BRANCH =~ /^(release)$/
  allow_failure: true
  when: manual  
  tags:
    - ${gitlab_test1_ce_runner}

deploy_test3:
  stage: deploy_test
  image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
  variables:
    CLUSTER: tefde-mdoi-gke-cluster-test-3
    ENVIRONMENT: ${CI_ENVIRONMENT_NAME}
    GIT_REPO: ${HELM_PROJECT_NAME}
    NAMESPACE: ${CI_ENVIRONMENT_NAME}
  environment:
    name: ${HELM_PROJECT_NAME}-test3
    url: https://${CI_ENVIRONMENT_NAME}.mdoi-test.gcp.de.pri.o2.com
  before_script:
# Authenticate with GKE
    - echo "$SERVICE_ACCOUNT_KEY_TEST" > tefde-gcp-mdoi-test-frontend.json
    - gcloud auth activate-service-account project-sa@tefde-gcp-mdoi-test-frontend.iam.gserviceaccount.com --key-file=tefde-gcp-mdoi-test-frontend.json    
    - gcloud container clusters get-credentials tefde-mdoi-gke-cluster-test-3 --region europe-west3 --project tefde-gcp-mdoi-test-gke
    - echo "DORA Before Deployments Details To Be Published as a DeployReady Event"
    - *global_extract_commit_message
    # Run event script for STARTED
    - |
        export EXTRA_ARGS="started ${CI_PIPELINE_IID} TEST3 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
    - *global_trigger_eventDeployReady_script   
  script:
    - env | sort
    - echo ${CI_ENVIRONMENT_NAME}
    - echo ${HELM_PROJECT_NAME}
    - export HELM_EXPERIMENTAL_OCI=1
    - export DEPLOYS=$(helm ls -n $NAMESPACE | grep ${CI_ENVIRONMENT_NAME} | wc -l)
    - helm ls -n $NAMESPACE
    - helm repo add ${CI_ENVIRONMENT_NAME} ${HELM_REGISTRY_STAGE} --username ${HELM_REPO_LOGIN} --password ${HELM_REPO_PASSWORD}
    - helm repo update
    - helm pull ${CI_ENVIRONMENT_NAME}/${HELM_PROJECT_NAME} --version=${RELEASE_VERSION} --untar
    - ls -la ${HELM_PROJECT_NAME}
    - if [ ${DEPLOYS}  -eq 0 ]; then helm install ${CI_ENVIRONMENT_NAME} ${HELM_PROJECT_NAME}/ -f ${HELM_PROJECT_NAME}/values-test3.yaml --set image.tag=${CI_PIPELINE_IID} -n $NAMESPACE --wait --timeout=300s; else helm upgrade ${CI_ENVIRONMENT_NAME} ${HELM_PROJECT_NAME}/ -f ${HELM_PROJECT_NAME}/values-test3.yaml --set image.tag=${CI_PIPELINE_IID} -n $NAMESPACE --wait --timeout=300s; fi    
    - helm ls -n $NAMESPACE
    - kubectl get pods -n $NAMESPACE
  after_script:
   - echo "DORA After Deployments Details To Be Published as a DeployReady Event"
    ###############################################################################  
   - *global_extract_commit_message
    # Run event script for STARTED
   - |
        STATUS=${CI_JOB_STATUS}
        echo "Detected job status: ${STATUS}"
        export EXTRA_ARGS="${STATUS} ${CI_PIPELINE_IID} TEST3 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
   - *global_trigger_eventDeployReady_script
  rules:
    - if: $CI_COMMIT_BRANCH =~ /^(release)$/
  allow_failure: true
  when: manual  
  tags:
    - ${gitlab_test1_ce_runner}

deploy_test4:
  stage: deploy_test
  image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
  variables:
    CLUSTER: tefde-mdoi-gke-cluster-test-4
    ENVIRONMENT: ${CI_ENVIRONMENT_NAME}
    GIT_REPO: ${HELM_PROJECT_NAME}
    NAMESPACE: ${CI_ENVIRONMENT_NAME}
  environment:
    name: ${HELM_PROJECT_NAME}-test4
    url: https://${CI_ENVIRONMENT_NAME}.mdoi-test.gcp.de.pri.o2.com
  before_script:
# Authenticate with GKE
    - echo "$SERVICE_ACCOUNT_KEY_TEST" > tefde-gcp-mdoi-test-frontend.json
    - gcloud auth activate-service-account project-sa@tefde-gcp-mdoi-test-frontend.iam.gserviceaccount.com --key-file=tefde-gcp-mdoi-test-frontend.json    
    - gcloud container clusters get-credentials tefde-mdoi-gke-cluster-test-4 --region europe-west3 --project tefde-gcp-mdoi-test-gke
    - echo "DORA Before Deployments Details To Be Published as a DeployReady Event"
    - *global_extract_commit_message
    # Run event script for STARTED
    - |
        export EXTRA_ARGS="started ${CI_PIPELINE_IID} TEST4 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
    - *global_trigger_eventDeployReady_script  
  script:
    - env | sort
    - echo ${CI_ENVIRONMENT_NAME}
    - echo ${HELM_PROJECT_NAME}
    - export HELM_EXPERIMENTAL_OCI=1
    - export DEPLOYS=$(helm ls -n $NAMESPACE | grep ${CI_ENVIRONMENT_NAME} | wc -l)
    - helm ls -n $NAMESPACE
    - helm repo add ${CI_ENVIRONMENT_NAME} ${HELM_REGISTRY_STAGE} --username ${HELM_REPO_LOGIN} --password ${HELM_REPO_PASSWORD}
    - helm repo update
    - helm pull ${CI_ENVIRONMENT_NAME}/${HELM_PROJECT_NAME} --version=${RELEASE_VERSION} --untar
    - ls -la ${HELM_PROJECT_NAME}
    - if [ ${DEPLOYS}  -eq 0 ]; then helm install ${CI_ENVIRONMENT_NAME} ${HELM_PROJECT_NAME}/ -f ${HELM_PROJECT_NAME}/values-test4.yaml --set image.tag=${CI_PIPELINE_IID} -n $NAMESPACE --wait --timeout=300s; else helm upgrade ${CI_ENVIRONMENT_NAME} ${HELM_PROJECT_NAME}/ -f ${HELM_PROJECT_NAME}/values-test4.yaml --set image.tag=${CI_PIPELINE_IID} -n $NAMESPACE --wait --timeout=300s; fi    
    - helm ls -n $NAMESPACE
    - kubectl get pods -n $NAMESPACE
  after_script:
   - echo "DORA After Deployments Details To Be Published as a DeployReady Event"
    ###############################################################################  
   - *global_extract_commit_message
    # Run event script for STARTED
   - |
        STATUS=${CI_JOB_STATUS}
        echo "Detected job status: ${STATUS}"
        export EXTRA_ARGS="${STATUS} ${CI_PIPELINE_IID} TEST4 ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
   - *global_trigger_eventDeployReady_script
  rules:
    - if: $CI_COMMIT_BRANCH =~ /^(release)$/
  allow_failure: true
  when: manual  
  tags:
    - ${gitlab_test1_ce_runner}          
############################################################################################################
# Deployment script for deploying to env preprod from TAG branch
deploy_preprod:
  stage: deploy_preprod
  image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
  variables:
    CLUSTER: tefde-mdoi-gke-cluster-preprod-1
    ENVIRONMENT: ${CI_ENVIRONMENT_NAME}
    GIT_REPO: ${HELM_PROJECT_NAME}
    NAMESPACE: ${CI_ENVIRONMENT_NAME}
  environment:
    name: ${HELM_PROJECT_NAME}-preprod
    url: https://${CI_ENVIRONMENT_NAME}.mdoi-preprod.gcp.de.pri.o2.com
  before_script:
# Authenticate with GKE
    - echo "$SERVICE_ACCOUNT_KEY_PREPROD" > tefde-gcp-mdoi-preprod-frontend.json
    - gcloud auth activate-service-account project-sa@tefde-gcp-mdoi-pre-prod.iam.gserviceaccount.com --key-file=tefde-gcp-mdoi-preprod-frontend.json    
    - gcloud container clusters get-credentials tefde-mdoi-gke-cluster-preprod-1 --region europe-west3 --project tefde-gcp-mdoi-pre-prod-gke
    - echo "DORA Before Deployments Details To Be Published as a DeployReady Event"
    - *global_extract_commit_message
    # Run event script for STARTED
    - |
        export EXTRA_ARGS="started ${CI_PIPELINE_IID} PREPROD ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
    - *global_trigger_eventDeployReady_script   
  script:
    - env | sort
    - echo ${CI_ENVIRONMENT_NAME}
    - echo ${HELM_PROJECT_NAME}
    - export HELM_EXPERIMENTAL_OCI=1
    - export DEPLOYS=$(helm ls -n $NAMESPACE | grep ${CI_ENVIRONMENT_NAME} | wc -l)
    - helm ls -n $NAMESPACE
    - helm repo add ${CI_ENVIRONMENT_NAME} ${HELM_REGISTRY_RELEASE} --username ${HELM_REPO_LOGIN} --password ${HELM_REPO_PASSWORD}
    - helm repo update
    - helm pull ${CI_ENVIRONMENT_NAME}/${HELM_PROJECT_NAME} --version=${PROD_VERSION} --untar
    - ls -la ${HELM_PROJECT_NAME}
    - if [ ${DEPLOYS}  -eq 0 ]; then helm install ${CI_ENVIRONMENT_NAME} ${HELM_PROJECT_NAME}/ -f ${HELM_PROJECT_NAME}/values-preprod1.yaml --set image.tag=${CI_COMMIT_TAG} -n $NAMESPACE --wait --timeout=300s; else helm upgrade ${CI_ENVIRONMENT_NAME} ${HELM_PROJECT_NAME}/ -f ${HELM_PROJECT_NAME}/values-preprod1.yaml --set image.tag=${CI_COMMIT_TAG} -n $NAMESPACE --wait --timeout=300s; fi    
    - helm ls -n $NAMESPACE
    - kubectl get pods -n $NAMESPACE
  after_script:
   - echo "DORA After Deployments Details To Be Published as a DeployReady Event"
    ###############################################################################  
   - *global_extract_commit_message
    # Run event script for STARTED
   - |
        STATUS=${CI_JOB_STATUS}
        echo "Detected job status: ${STATUS}"
        export EXTRA_ARGS="${STATUS} ${CI_PIPELINE_IID} PREPROD ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
   - *global_trigger_eventDeployReady_script
  rules:
    # - if: $CI_COMMIT_BRANCH =~ /^(release)$/
    - if: $CI_COMMIT_TAG
  allow_failure: true
  tags:
    - ${gitlab_preprod1_ce_runner}        
############################################################################################################
# Deployment script for deploying to env prod from TAG branch
deploy_prod:
  stage: deploy_prod
  image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
  variables:
    CLUSTER: tefde-mdoi-gke-cluster-prod-1
    ENVIRONMENT: ${CI_ENVIRONMENT_NAME}
    GIT_REPO: ${HELM_PROJECT_NAME}
    NAMESPACE: ${CI_ENVIRONMENT_NAME}
  environment:
    name: ${HELM_PROJECT_NAME}-prod
    url: https://${CI_ENVIRONMENT_NAME}.mdoi-prod.gcp.de.pri.o2.com
  before_script:
# Authenticate with GKE
    - echo "$SERVICE_ACCOUNT_KEY_PROD" > tefde-gcp-mdoi-prod-frontend.json
    - gcloud auth activate-service-account project-sa@tefde-gcp-mdoi-prod-frontend.iam.gserviceaccount.com --key-file=tefde-gcp-mdoi-prod-frontend.json    
    - gcloud container clusters get-credentials tefde-mdoi-gke-cluster-prod-1 --region europe-west3 --project tefde-gcp-mdoi-prod-gke
    - echo "DORA Before Deployments Details To Be Published as a DeployReady Event"
    ################################################################################
    - *global_extract_commit_message
    # Run event script for STARTED
    - |
        export EXTRA_ARGS="started ${CI_PIPELINE_IID} PROD ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
    - *global_trigger_eventDeployReady_script 

  script:
    - env | sort
    - echo ${CI_ENVIRONMENT_NAME}
    - echo ${HELM_PROJECT_NAME}
    - export HELM_EXPERIMENTAL_OCI=1
    - export DEPLOYS=$(helm ls -n $NAMESPACE | grep ${CI_ENVIRONMENT_NAME} | wc -l)
    - helm ls -n $NAMESPACE
    - helm repo add ${CI_ENVIRONMENT_NAME} ${HELM_REGISTRY_RELEASE} --username ${HELM_REPO_LOGIN} --password ${HELM_REPO_PASSWORD}
    - helm repo update
    - helm pull ${CI_ENVIRONMENT_NAME}/${HELM_PROJECT_NAME} --version=${PROD_VERSION} --untar
    - ls -la ${HELM_PROJECT_NAME}
    - if [ ${DEPLOYS}  -eq 0 ]; then helm install ${CI_ENVIRONMENT_NAME} ${HELM_PROJECT_NAME}/ -f ${HELM_PROJECT_NAME}/values-prod.yaml --set image.tag=${CI_COMMIT_TAG} -n $NAMESPACE --wait --timeout=300s; else helm upgrade ${CI_ENVIRONMENT_NAME} ${HELM_PROJECT_NAME}/ -f ${HELM_PROJECT_NAME}/values-prod.yaml --set image.tag=${CI_COMMIT_TAG} -n $NAMESPACE --wait --timeout=300s; fi    
    - helm ls -n $NAMESPACE
    - kubectl get pods -n $NAMESPACE
  after_script:
   - echo "DORA After Deployments Details To Be Published as a DeployReady Event"
    ###############################################################################  
   - *global_extract_commit_message
    # Run event script for STARTED
   - |
        STATUS=${CI_JOB_STATUS}
        echo "Detected job status: ${STATUS}"
        export EXTRA_ARGS="${STATUS} ${CI_PIPELINE_IID} PROD ${CI_PIPELINE_ID}"
        echo ${EXTRA_ARGS}
   - *global_trigger_eventDeployReady_script

  rules:
    # - if: $CI_COMMIT_BRANCH =~ /^(release)$/
    - if: $CI_COMMIT_TAG
  allow_failure: false
  when: manual
  tags:
    - ${gitlab_prod1_ce_runner}
############################################################################################################


gitlab-ci-helm-template.ym===================================

variables:
  GIT_STRATEGY: clone
  DOCKER_HOST: tcp://localhost:2375
  DOCKER_TLS_CERTDIR: ""

services:
  - docker:19.03.12-dind

stages:
  - package
  - deploy_develop_registry
  - deploy_release_registry
  - deploy_master_registry

package:
  stage: package
  image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
  variables:
    BUILD_NUMBER: ${CI_PIPELINE_IID}
  script:
    - sed -i "s/new_version/${CI_PIPELINE_IID}/g" Chart.yaml
    # - helm lint ./
    - helm package ./
    - pwd && ls -la
    - echo ${CI_PROJECT_NAME}-$(awk '/^version/ {print $2}' Chart.yaml).tgz
  rules:
    - if: $CI_COMMIT_BRANCH =~ /^(master|release|develop|release-.*)$/
  allow_failure: false
  artifacts:
    when: always
    paths:
      - "*.tgz"
      - ./${CI_PROJECT_NAME}-$(awk '/^version/ {print $2}' Chart.yaml).tgz
      - Chart.yaml
  tags:
    - ${gitlab_dev_k8s_runner}

deploy_develop_registry:
  stage: deploy_develop_registry
  image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
  variables:
    BUILD_NUMBER: ${CI_PIPELINE_IID}
  script:
    - helm repo add ${CI_PROJECT_NAME} ${HELM_REGISTRY_SNAPSHOT} --username ${HELM_REPO_LOGIN} --password ${HELM_REPO_PASSWORD}
    - curl -u ${HELM_REPO_LOGIN}:${HELM_REPO_PASSWORD} ${HELM_REGISTRY_SNAPSHOT} --upload-file ${CI_PROJECT_NAME}-$(awk '/^version/ {print $2}' Chart.yaml).tgz -v
    - curl --request PUT --header "PRIVATE-TOKEN:${gitlab_token}" "https://dot-portal.de.pri.o2.com/gitlab/api/v4/projects/${PROJECT_ID}/variables/DEVELOP_VERSION" --form "value=$(awk '/^version/ {print $2}' Chart.yaml)"
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"
  allow_failure: false
  when: always
  tags:
    - ${gitlab_dev_k8s_runner}

deploy_release_registry:
  stage: deploy_release_registry
  image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
  variables:
    BUILD_NUMBER: ${CI_PIPELINE_IID}
  script:
    - helm repo add ${CI_PROJECT_NAME} ${HELM_REGISTRY_STAGE} --username ${HELM_REPO_LOGIN} --password ${HELM_REPO_PASSWORD}
    - curl -u ${HELM_REPO_LOGIN}:${HELM_REPO_PASSWORD} ${HELM_REGISTRY_STAGE} --upload-file ${CI_PROJECT_NAME}-$(awk '/^version/ {print $2}' Chart.yaml).tgz -v
    - curl --request PUT --header "PRIVATE-TOKEN:${gitlab_token}" "https://dot-portal.de.pri.o2.com/gitlab/api/v4/projects/${PROJECT_ID}/variables/RELEASE_VERSION" --form "value=$(awk '/^version/ {print $2}' Chart.yaml)"
  rules:
    #- if: $CI_COMMIT_BRANCH == "release"
    - if: $CI_COMMIT_BRANCH =~ /^(release|release-.*)$/
  allow_failure: false
  when: manual
  tags:
    - ${gitlab_dev_k8s_runner}

deploy_master_registry:
  stage: deploy_master_registry
  image: $DOCKER_REGISTRY_URL/deploy/kube-tools-aws:latest
  variables:
    BUILD_NUMBER: ${CI_PIPELINE_IID}
  script:
    - helm repo add ${CI_PROJECT_NAME} ${HELM_REGISTRY_RELEASE} --username ${HELM_REPO_LOGIN} --password ${HELM_REPO_PASSWORD}
    - curl -u ${HELM_REPO_LOGIN}:${HELM_REPO_PASSWORD} ${HELM_REGISTRY_RELEASE} --upload-file ${CI_PROJECT_NAME}-$(awk '/^version/ {print $2}' Chart.yaml).tgz -v
    - curl --request PUT --header "PRIVATE-TOKEN:${gitlab_token}" "https://dot-portal.de.pri.o2.com/gitlab/api/v4/projects/${PROJECT_ID}/variables/PROD_VERSION" --form "value=$(awk '/^version/ {print $2}' Chart.yaml)"
  rules:
    - if: $CI_COMMIT_BRANCH == "master"
  allow_failure: false
  when: manual
  tags:
    - ${gitlab_dev_k8s_runner}               
===============================================================================
alues-test1.yaml========================================

# Default values for netsite-federation.
# This is a YAML-formatted file.
# Declare variables to be passed into your templates.

replicaCount: 1
image:
  repository: docker-releases.dot-portal.de.pri.o2.com/mdoi/netsite-federation/develop
  pullPolicy: Always
  # Overrides the image tag whose default is the chart appVersion.
  tag: "latest"

imagePullSecrets:
  - name: netsite-federation-ci-pull-secret 
nameOverride: ""
fullnameOverride: ""

serviceAccount:
  # Specifies whether a service account should be created
  create: true
  # Annotations to add to the service account
  annotations: {}
  # The name of the service account to use.
  # If not set and create is true, a name is generated using the fullname template
  name: ""

podAnnotations: {}

podSecurityContext: {}
  # fsGroup: 2000

securityContext: {}
  # capabilities:
  #   drop:
  #   - ALL
  # readOnlyRootFilesystem: true
  # runAsNonRoot: true
  # runAsUser: 1000

service:
  type: ClusterIP
  port: 7001

ingress:
  enabled: true
  className: ""
  annotations: 
    kubernetes.io/ingress.class: "nginx"
  hosts:
    - host: netsite-federation-test1.mdoi-test.gcp.de.pri.o2.com 
      paths:
        - path: /
          pathType: ImplementationSpecific
  tls: []
  #  - secretName: chart-example-tls
  #    hosts: 
  #
  #      - chart-example.local

resources: 
  # We usually recommend not to specify default resources and to leave this as a conscious
  # choice for the user. This also increases chances charts run on environments with little
  # resources, such as Minikube. If you do want to specify resources, uncomment the following
  # lines, adjust them as necessary, and remove the curly braces after 'resources:'.
  limits:
    cpu: 1 
    memory: 2Gi
    ephemeral-storage: "4Gi"
  requests:
    cpu: 250m
    memory: 1Gi
    ephemeral-storage: "2Gi"

autoscaling:
  enabled: false
  minReplicas: 1
  maxReplicas: 100
  targetCPUUtilizationPercentage: 80
  targetMemoryUtilizationPercentage: 80

nodeSelector: {}

tolerations: []

affinity: {}

livenessProbe:
  path: "/actuator/health"
  initialDelaySeconds: ""
  periodSeconds: ""
  failureThreshold: ""
readinessProbe:
  path: "/actuator/health"
  initialDelaySeconds: ""
  periodSeconds: ""
  failureThreshold: ""

neo4j:
  spring_datasource_neo4j_driver_class_name:  org.neo4j.jdbc.bolt.BoltDriver
  spring_datasource_neo4j_url:  jdbc:neo4j:bolt://10.190.153.18:7687
  spring_datasource_neo4j_jdbcUrl:  jdbc:neo4j:bolt://10.190.153.16:7687
  spring_datasource_neo4j_username: neo4j
  spring_datasource_neo4j_password: drni

postgres:
  spring_datasource_postgres_url: jdbc:postgresql://10.190.153.19:15432/tron
  spring_datasource_postgres_username: super
  spring_datasource_postgres_password: bpadmin@123
  spring_datasource_postgres_driverClassName: org.postgresql.Driver

kafka:
  kafka_bootstrap_server: 100.64.215.96:9092
  kafka_change_generator_topic: com.bp.inv.netsiteFederation

Event:
  events_generating_disabled: "false"
  load_data_oracle_disabled: "false"
  isMockFederation: "false"
  #truncate_data: "country,city,building,network,device"


============================



