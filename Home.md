# Create a release
- release process uses the github action 
  - https://github.com/tchapgouv/tchap-identite/blob/develop/.github/workflows/create-release.yml which is based on :
    - https://github.com/anothrNick/github-tag-action#bumping
- create a commit in branch `main` with a comment **#patch**, **#minor** or **#major** depending on which semver number you want to increment
- name that commit : bump **#patch**, **#minor** or **#major** version

- a release will be built and provided here : https://github.com/tchapgouv/tchap-identite/releases with the artifacts
  - for example : [tchap-identite-1.0.2.jar](https://github.com/tchapgouv/tchap-identite/releases/download/1.0.2/tchap-identite-1.0.2.jar)


# How to deploy a review app
- create a PR on repo to create a review app
- connect to scalingo to edit the environment variables list of the review app
- duplicate all environment variables from app `tchap-id-dev`
- check that there is no `secnum` reference in environment variables
- change the hostname to what the review app url is : 
  - example : `KC_HOSTNAME=tchap-id-dev-pr175.osc-fr1.scalingo.io`
  - no reference to the `secnum` region should appear
- relaunch the review app to take the new environment variables list
  - to do so, restart the web container



# Deploiement
1. Creer un compte service pour Tchap Identite en Prod
2. Mettre a jour la variable d'env : TCHAP_HOME_SERVER_LIST=[liste des home servers (ex:i.tchap.gouv.fr,e.tchap.gouv.fr)]
3. Mettre a jour la variable d'env : TCHAP_UNAUTHORIZED_HOME_SERVER_LIST=[liste des home servers non authorises (ex:e.tchap.gouv.fr,agent.externe.tchap.gouv.fr,agent.collectivites.tchap.gouv.fr)]