
# Change Log

## [1.7.23] - 2026-12-24

### Added

### Changed

Custom Zenservice certificate with full chain

### Fixed

Optional creation of TLS secrets CCXAIServices (COS and IAM)

## [1.7.23] - 2026-12-10

### Added

### Changed

TLS secrets CCXAIServices (COS and IAM)

### Fixed

## [1.7.22] - 2026-12-03

### Added

- Content Assistant ObjectStore metadata setup [work in progress]

### Changed

Added secrets for CCXAIServices

### Fixed

## [1.7.21] - 2026-11-25

### Added

- Content Assistant [work in progress]

### Changed

### Fixed

Wrong definition of variables CP4BA_INST_GENAI_WX_RUNTIME_AGENT_WATSONX_MODEL_ID and CP4BA_INST_GENAI_WX_AUTHORING_AGENT_WATSONX_MODEL_ID in .properties


## [1.7.20] - 2026-11-23

### Added

- Custom OpenSearch cluster installation

### Changed

### Fixed

## [1.7.19] - 2026-11-17

### Added

- Optional AddOns added to TOS object store in yaml templates
- CP4BA_INST_GENAI_WX_RUNTIME_AGENT_WATSONX_MODEL_ID (LLM name, eg: openai/gpt-oss-120b )
- CP4BA_INST_GENAI_WX_AUTHORING_AGENT_WATSONX_MODEL_ID (LLM name, eg: openai/gpt-oss-120b )

### Changed

### Fixed

## [1.7.18] - 2026-11-12

### Added

### Changed

Size tuning for 'workflow_authoring_configuration.jvm_customize_options' for size attachment (HTTP 413 importing large project/solution)

### Fixed


## [1.7.17] - 2026-11-11

### Added

### Changed

### Fixed

ADS GenAI secret XML payload.

## [1.7.16] - 2026-11-10

### Added

### Changed

### Fixed

GenAI project id generation in secret XML payload.

## [1.7.15] - 2026-11-04

### Added

RPA day 2 automations samples descriptions in README-RPA.md

### Changed

### Fixed


## [1.7.14] - 2026-11-03

### Added

RPA day 2 automations, added Projects management tools (see Samples section in cp4ba-rpa-day2-automations.sh)

### Changed

### Fixed


## [1.7.13] - 2026-11-02

### Added

RPA day 2 automations, added Computer Groups management tools (see Samples section in cp4ba-rpa-day2-automations.sh)

Added template for workflow-workstream Starter deployment

### Changed

### Fixed


## [1.7.12] - 2026-10-28

### Added

RPA day 2 automations, added Tenants, Users, Credential, CredentialPool management tools (see Samples section in cp4ba-rpa-day2-automations.sh)

### Changed

### Fixed


## [1.7.11] - 2026-10-23

### Added

RPA day 2 automations ... work in progress

### Changed

### Fixed


## [1.7.10] - 2026-10-12

### Added

LDAP installation for managed RPA deployments

### Changed

### Fixed


## [1.7.9] - 2026-10-08

### Added

### Changed

### Fixed

Fixed RPA script and congigurations


## [1.7.8] - 2026-09-30

### Added

### Changed

### Fixed

Fixed logic tests for external certificates presence in checkExtDbCertificates()

## [1.7.7] - 2026-09-28

### Added

WfPS runtime configuration

### Changed

### Fixed


## [1.7.6] - 2026-09-25

### Added

### Changed

Run of step 'cp4ba-show-cluster-config.sh' is now optional.

If needed, set in your shell the var CP4BA_INST_SHOW_CLUSTER_CONFIG to "true" the run './cp4ba-one-shot-installation.sh'
```bash
export CP4BA_INST_SHOW_CLUSTER_CONFIG="true"
```

### Fixed


## [1.7.5] - 2026-09-24

### Added

### Changed

Comments in v26 .yaml templates

### Fixed


## [1.7.4] - 2026-09-10

### Added

RPA Runtime deployment for managed and unmanaged environments.

### Changed

### Fixed

cp4ba-install-rpa.sh


## [1.7.3] - 2026-08-26

### Added

RPA Runtime deployment

BAW Authoring+BAI+AE+ADS deployment

### Changed

### Fixed


## [1.7.2] - 2026-08-21

### Added

ODM Authoring+BAI deployment

ODM Runtime deployment

ODM Runtime+BAI deployment

### Changed

### Fixed


## [1.7.2] - 2026-08-20

### Added

ODM Authoring deployment

### Changed

### Fixed


## [1.7.1] - 2026-08-18

### Added

ADS Designer+Runtime+BAI deployment

ADS Runtime deployment

ADS Runtime+BAI deployment

### Changed

Create database tools

### Fixed

Minor errors in ADS .sql files (duplicate user/role statement)

## [1.7.0] - 2026-08-14

### Added

ADS Designer+Runtime deployment

### Changed

### Fixed


## [1.6.16] - 2026-08-06

Tested all configurations with v26-IF001

### Added

### Changed

Clean .properties for v26.

### Fixed


## [1.6.15] - 2026-08-03

### Added

### Changed

GenAI default variables in .properties (all set can be injected as env vars in shell overridding .properties empty values)

### Fixed


## [1.6.14] - 2026-08-02

### Added

### Changed

TLS secret names for authoring environment, defaulted to github.com

### Fixed


## [1.6.13] - 2026-07-24

### Added


### Changed

### Fixed

Corrected wrong concatenation naming for CP4BA_INST_DB_TOS_SCHEMA_ variables tablespaces section. 

          oc_cpe_obj_store_workflow_data_tbl_space: "${CP4BA_INST_DB_TOS_SCHEMA_DATA}"

          oc_cpe_obj_store_workflow_index_tbl_space: "${CP4BA_INST_DB_TOS_SCHEMA_INDEX}"
          
          oc_cpe_obj_store_workflow_blob_tbl_space: "${CP4BA_INST_DB_TOS_SCHEMA_BLOB}"          

## [1.6.12] - 2026-07-22

### Added

Added scripts for customizable operations (shell scripts you can code to your liking) for PreInstallation, PreDeployment, PostDeployment, and PostInstallation phases.

To abort the entire procedure from a custom script, use "exit 1".

### Changed

### Fixed

## [1.6.11] - 2026-07-20

### Added

### Changed

Removed deprecated tool 'cp4ba-configure-genai.sh' from main deployment.

### Fixed


## [1.6.10] - 2026-07-19

### Added

### Changed

GenAI configuration for workplace and authoring assistants in 
cp4ba-config-tune/templates-custom-xml/lombardi-custom-xml-template-sample-genai-agent

### Fixed


## [1.6.9] - 2026-07-17

### Added

### Changed

GenAI configuration (properties, templates, scripts)

### Fixed


## [1.6.8] - 2026-07-14

### Added

### Changed

Helm prerequisite for model gateway deployment

Added checks on the validity of the generated CR in case of undefined variables and possible attributes with a 'null' value.

### Fixed


## [1.6.7] - 2026-07-13

### Added

Some env configuration files

### Changed

Some env configuration files

### Fixed


## [1.6.6] - 2026-07-09

### Added

### Changed

Some env configuration files

### Fixed


## [1.6.5] - 2026-07-08

### Added

### Changed

App engine variables (.properties) and structure (.yaml)

### Fixed

Fixed // if front of tablespace location

## [1.6.4] - 2026-07-07

Tested ok

- configs26/env1-authoring-baw-bai.properties
- configs26/env1-authoring-baw-bai-ae.properties
- configs26/env1-authoring-wfps-pfs-bai.properties
- configs26/env1-runtime-baw-bai.properties
- configs26/env1-runtime-opensearch-foundation.properties

### Added

### Changed

### Fixed

## [1.6.3] - 2026-07-04

Alpha test for authoring and runtime envs.

### Added

### Changed

### Fixed


## [1.6.2] - 2026-07-03

### Added

### Changed

### Fixed

Configurations, templates


## [1.6.1] - 2026-07-02

### Added


### Changed

- External BTS secret and certificate management

see:
cp4ba-create-secrets.sh
  _createConfigMapBts (customPropertyValue1...)
  v26 comments
cp4ba-create-external-db-certificates.sh
  version based data 
cp4ba-deploy-env.sh
  verifyCreateSecretsForExternalDb

- .yaml Templates
- .sql Templates

### Fixed


## [1.6.0] - 2026-06-27

### Added

New environment variable 

export CP4BA_AUTO_ACCEPT_LICENSE="Yes"

### Changed

### Fixed


## [1.5.4] - 2026-06-24

### Added

Configuration files for Opensearch only environment

### Changed

### Fixed

Minor logs in cp4ba-deploy-env.sh

## [1.5.3] - 2026-06-22

### Added

Configuration files for multiple BAW Runtimes

### Changed

### Fixed


## [1.5.2] - 2026-06-20

### Added

### Changed

Deployment automatically adds (cp4ba-config-tune) secrets and patch configurations for BAW authoring and runtime environments (lombardi_custom_xml_secret_name, custom_xml_secret_name).

For WFPS deployments you can add manually the secrets and configuration using tool 'cp4ba-config-tune'. 

### Fixed


## [1.5.1] - 2026-06-18

### Added

Package for Liberty and Lombardi custom xml configurations. 

### Changed

Deprecated GEN-AI configuration (use: cp4ba-config-tune and snippets in secret)

### Fixed

## [1.5.0] - 2026-06-11

### Added

Cluster configuration details.

### Changed


### Fixed


## [1.4.8] - 2026-06-09

### Added

Configuration for virtual users (up to 1000 for stress tests).
Configuration for crash tests (insufficent resources/connections/etc...).

### Changed

Creation order for self signed certificates.
Configuration for external DBs (out of namespace).

### Fixed


## [1.4.7] - 2026-05-31

### Added

### Changed

Postgres max connections up to 1000 in .conf

### Fixed

## [1.4.6] - 2026-05-27

### Added

Variables and configurations for tuning database connection pools.

### Changed

### Fixed

Secrets not configured for external IM/ZEN/BTS db in authoring environment.


## [1.4.5] - 2026-05-25

### Added

### Changed

### Fixed

cp4ba-install-db.sh, wrong call to function setupCertificatesAndSecrets

## [1.4.4] - 2026-05-21

### Added

Custom database (Postgres pod in namespace) and JNDI configuration in authoring environment. 
see 'Custom db' section in env1-authoring-baw-multi-db.properties

### Changed

### Fixed

## [1.4.3] - 2026-05-19

### Added

Network policy installation 

see cp4ba-create-networkpolicies.sh and folder templates-networkpolicies for policy samples

### Changed

### Fixed

## [1.4.2] - 2026-05-18

### Added

### Changed

Postgres storage configuration

### Fixed

## [1.4.1] - 2026-05-12

### Added

### Changed

Log messages

### Fixed

## [1.4] - 2026-05-10

### Added

Added dependency on cp4ba-logger project.

### Changed

### Fixed

## [1.3.7] - 2026-05-08

Created branch v25

### Added

### Changed

### Fixed

## [1.3.6] - 2026-05-05

### Added

### Changed

### Fixed

External database configuration endpoints and certificates.


## [1.3.5] - 2026-04-09

### Added

### Changed

### Fixed

Incorrect export variables in cp4ba-install-operators.sh was preventing installation of operator catalog pods in same deployment namespaces (maximum isolation)

## [1.3.4] - 2026-04-02

### Added

File 'configs-relationships.md' for configuration files documentation.

### Changed

Some optimizations in configuration files.

### Fixed

## [1.3.3] - 2026-03-27

### Added

New var CP4BA_INST_TMP_FOLDER to use a temporary folder, if not set '/tmp' is used. 

```bash
export CP4BA_INST_TMP_FOLDER="/opt/mytempfolder"
CONFIG_FILE="...path to your config file..."
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -k 25.0.1
```

### Changed


### Fixed

## [1.3.2] - 2026-03-23

### Added

### Changed


### Fixed

GenAI configuration.

## [1.3.1] - 2026-02-24

### Added
Support for external Postgres database (Zen, BTS, IM)

Configuration and deployment for BAW production deployment 

### Changed

Configuration and deployment for BAW Authoring production deployment 

### Fixed

## [1.3.2] - 2026-02-27

### Added

### Changed

Minor optimizations

### Fixed

## [1.3.0] - 2026-02-10

### Added

Configuration and deployment for Authoring production deployment 

### Changed
Support for v25.0.1 (WARNING USE AS TECH PREVIEW ONLY)
Support for Common services operator version 'v4.15.0' onward (cp-console route removed)
https://www.ibm.com/support/pages/cp-console-route-customization-changed-cloud-pak-foundational-services-414-and-prior-customizations-are-lost-during-upgrade?view=full

### Fixed

## [1.2.0] - 2025-09-17

### Added

### Changed
Support for v25.x

### Fixed
Set a workaround to avoid operator bug (commented the tag "replicas" in baw_configuration, the default value is 1). 
Scale up manually after deployment if needed.

## [1.1.8] - 2025-06-23

### Added

### Changed
Support for v25.x

### Fixed
installCasePackMgr pattern matching to support v25


## [1.1.7] - 2025-04-03

### Added

### Changed

### Fixed
waitForBawStatefulSetReady



## [1.1.6] - 2025-03-06

### Added

### Changed
Changed predefined value in template files, now is

  <b>sc_deployment_profile_size: "${CP4BA_INST_DEPL_PROFILE_SIZE}"</b>


### Fixed

## [1.1.5] - 2025-03-02

### Added

GenAI configuration for "starter" deployment.

GenAI "production" configuration will arrive as soon as possible.

see section 'BAStudio GenAI configuration' in .properties file
```
# BAStudio GenAI configuration
export CP4BA_INST_GENAI_ENABLED="${CP4BA_INST_GENAI_ENABLED:-false}"
export CP4BA_INST_GENAI_WX_AUTH_SECRET="watsonx-ai-secret"
# set your values here or set following env vars in shell before run main script 
# export _WX_USERID=, export _WX_APIKEY=, export _WX_PRJ_ID=, export _WX_URL_PROVIDER=
export CP4BA_INST_GENAI_WX_USERID="my-user-id@ibm.com"
export CP4BA_INST_GENAI_WX_APIKEY="your-apy-key-from-watsonx-ibm-cloud"
export CP4BA_INST_GENAI_WX_PRJ_ID="your-project-id-from-watsonx-ibm-cloud"
export CP4BA_INST_GENAI_WX_URL_PROVIDER="https://your-region.ml.cloud.ibm.com"
```
for details see 'scripts/cp4ba-configure-genai.sh'

### Changed

### Fixed

## [1.1.4] - 2025-02-05

### Added

### Changed

Added clarification messages for missing parameters and invalid combinations 

### Fixed


## [1.1.3] - 2024-08-12

### Added

### Changed

Moved .sql template files in dedicated folder 'templates-sql'.

### Fixed


## [1.1.2] - 2024-08-11

### Added

### Changed

Delete PFS operator to avoid federation failure (probably failed credential update), is a workaround.
Currently only supports configuration with operators and deployment in the same namespace.
Will be changed soon with dual namespace support.

### Fixed


## [1.1.1] - 2024-08-10

### Added

### Changed

Improved PFS federation fow BAW servers.

The algorithm waits for statefulset creation and readiness.

### Fixed


## [1.1.0] - 2024-08-05

### Added

Support for v24.x deployment (Starter configuration)

Now version and templetes are splitted in 'configs23' / 'templates23' and 'configs24' / 'templates24' folders.

### Changed

Some environment variables added for v24 version.

### Fixed


## [1.0.16] - 2024-07-02

### Added

Support for v24.x Case package manager

Contents split for 

https://github.com/IBM/cloud-pak/tree/master/repo/case/ibm-cp-automation

and

https://github.com/icp4a/cert-kubernetes/tree

### Changed

### Fixed

## [1.0.15] - 2024-07-01

### Added

Variable CP4BA_AUTO_SEPARATE_OPERATOR and CP4BA_AUTO_CS_SERVICE_NAMESPACE in all properties files

### Changed

### Fixed

## [1.0.14] - 2024-06-25

### Added

Variable CP4BA_AUTO_AIRGAP_MODE in all properties files

### Changed

### Fixed


## [1.0.13] - 2024-04-02

### Added

### Changed

### Fixed

* cp4ba-one-shot-installation.sh
  checkPrepreqTools: added test for 'yq' prerequisite

## [1.0.12] - 2024-02-20

### Added

Add custom TLS certificate on ZenService

### Changed

* cp4ba-deploy-env.sh

### Fixed
n/a


## [1.0.11] - 2024-02-08
New deployment option, configuration/template for FNCM Workflow.

New deployment option, configuration/template for ADS Runtime.

Tested with CP4BA v23.0.2-IF001

### Added
Added 'ADS' runtime deployment configurations (.properties, .yaml)


### Changed
Content deployment configurations (.properties, .yaml, .sql)
Up to 5 ObjectStores

* cp4ba-create-databases.sh
* cp4ba-create-secrets.sh

### Fixed
n/a


## [1.0.10] - 2024-01-30
New deployment option, configuration/template for Content (FNCM) CR.

### Added
Added 'Content' deployment configurations (.properties, .yaml, .sql)

### Changed
* cp4ba-one-shot-installation.sh
* cp4ba-deploy-env.sh
* cp4ba-create-secrets.sh
* cp4ba-create-databases.sh

### Fixed
n/a


## [1.0.9] - 2024-01-27
Minimal adjustments

### Added
n/a

### Changed
Logged activities
Renamed some configuration samples

### Fixed
n/a


## [1.0.8] - 2024-01-25
Minimal adjustments

### Added
n/a

### Changed
cp4ba-one-shot-installation.sh
* launch of ./cp4ba-deploy-env.sh with variable num of params 

### Fixed
cp4ba-install-db.sh: wrong namespace in waitForClustersPostgresCRD


## [1.0.7] - 2024-01-25
Minimal adjustments

### Added
n/a

### Changed
cp4ba-deploy-env.sh
* waitDeploymentReadiness: code enforcement for data analysis in config map 'access-info'

### Fixed
n/a


## [1.0.6] - 2024-01-24
Minimal adjustments

### Added
n/a

### Changed
cp4ba-deploy-env.sh
* waitDeploymentReadiness: text of wait messages
* cp4ba-create-databases.sh: changed timeout limit wait pod ready (now 30 minutes to manage parallel installations load)
* cp4ba-deploy-env.sh: deployPreEnv / deployPostEnv, moved DB inst as Post action because of PostgreSQL CRD not yet available
* cp4ba-install-db.sh: waitForClustersPostgresCRD, added loop for CRD conditions 

### Fixed
* Timeout in 'waitForClustersPostgresCRD' during PostgreSQL installation when clusters.postgresql.k8s.enterprisedb.io not yet deployed


## [1.0.5] - 2024-01-22
Minimal adjustments

### Added
n/a

### Changed
cp4ba-deploy-env.sh
* waitDeploymentReadiness: update federate-only logic

### Fixed
n/a
 
## [1.0.4] - 2024-01-22
Minimal adjustments

### Added
n/a

### Changed
cp4ba-deploy-env.sh
* waitDeploymentReadiness: update wait-only logic

### Fixed
n/a
 
## [1.0.3] - 2024-01-22
Minimal adjustments

### Added
n/a

### Changed
cp4ba-deploy-env.sh
* federateBawsInDeployment: added PFS readiness check

### Fixed
n/a
 
## [1.0.2] - 2024-01-22
Minimal adjustments

### Added
cp4ba-install-db.sh
* waitForClustersPostgresCRD: wait for Postgres CRD creation

### Changed
cp4ba-deploy-env.sh
* deployPFS: launch pfs-deployment in embedded mode  
* waitDeploymentReadiness: added PFS readiness check

### Fixed
n/a
 
## [1.0.1] - 2024-01-19
Minor fixes

### Added
Added PFS configutation variable
 
### Changed
Separated logic for Federation and Hosting federated ProcessPortal to have only selected BAWs as federated ProcessPortal hosts

### Fixed
Federation function
 
## [1.0.0] - 2024-01-19
First release

### Added
n/a

### Changed
n/a
   
### Fixed
n/a
 
