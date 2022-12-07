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