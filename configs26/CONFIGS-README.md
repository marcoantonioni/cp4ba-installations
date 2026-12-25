# Configurations samples

## Single namespace for Environment, DB, LDAP 

-o skip operators

./cp4ba-deploy-env.sh -c ${CONFIG_FILE} -l ../configs26/_cfg-production-ldap-domain.properties

### v26

#### Base
_VV=26.0.0
_KK=26.0.0

#### IF001
_VV=26.0.1
_KK=26.0.0-IF001

#### IF002
_VV=26.0.2
_KK=26.0.0-IF002

#### IF003
_VV=26.0.3
_KK=26.0.0-IF003

#### IF004
_VV=26.0.4
_KK=26.0.0-IF004

#### Base version overridding template values
export CP4BA_BASE_VER="${CP4BA_BASE_VER:-26.0.0}"
export CP4BA_INST_APPVER="${CP4BA_BASE_VER}"

#### BAW/WfPS/BAI/PFS Authoring envs

last test: 20261102
```bash
_VV=26.0.4
_KK=26.0.0-IF004
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-starter-workflow-workstreams.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```


last test: 20261115
```bash
_VV=26.0.4
_KK=26.0.0-IF004
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-authoring-baw.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

last test: 20261125
```bash

export CP4BA_INST_CACMS_AIPROVIDER_API_KEY="..."
export CP4BA_INST_CACMS_AIPROVIDER_SPACE_ID="..."

_VV=26.0.5
_KK=26.0.0-IF005
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-authoring-baw-cacms.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

last test: 20261125
```bash

export CP4BA_INST_CACMS_AIPROVIDER_API_KEY="..."
export CP4BA_INST_CACMS_AIPROVIDER_SPACE_ID="..."

_VV=26.0.5
_KK=26.0.0-IF005
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-authoring-baw-cacms.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

last test: 20260806
```bash
_VV=26.0.2
_KK=26.0.0-IF002
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-authoring-baw-rpa.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

last test: 20260806
```bash
# !!!
export CP4BA_INST_GIT_TOKEN="your-token"

_VV=26.0.2
_KK=26.0.0-IF002
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-authoring-baw-cicd.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

last test: 20260806
```bash
_VV=26.0.2
_KK=26.0.0-IF002
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-authoring-baw-bai.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

last test: 20260806
```bash
_VV=26.0.4
_KK=26.0.0-IF004
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-authoring-baw-bai-ae.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

last test: 20260902
```bash
_VV=26.0.2
_KK=26.0.0-IF002
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-authoring-baw-bai-ae-rpa.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

last test: 20260806
```bash
_VV=26.0.2
_KK=26.0.0-IF002
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-authoring-wfps-pfs-bai.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

last test: 20260717
```bash

# !!!
export CP4BA_INST_GENAI_ENABLED="true"
export CP4BA_INST_GENAI_WX_APIKEY="...."
export CP4BA_INST_GENAI_WX_PRJ_ID="...."

_VV=26.0.4
_KK=26.0.0-IF004
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-authoring-baw-genai.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

last test: 20260720
```bash
export CP4BA_INST_GENAI_ENABLED="true"
export CP4BA_INST_GENAI_WX_APIKEY="...."
export CP4BA_INST_GENAI_WX_PRJ_ID="...."

_VV=26.0.2
_KK=26.0.0-IF002
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-authoring-baw-pfs-genai.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

#### Decision Authoring envs

```bash

export CP4BA_INST_GENAI_ENABLED="true"
export CP4BA_INST_GENAI_WX_APIKEY="...."
export CP4BA_INST_GENAI_WX_PRJ_ID="...."

export CP4BA_INST_ADS_GENAI_APIKEY="..."
export CP4BA_INST_ADS_GENAI_PRJ_ID="..."

_VV=26.0.4
_KK=26.0.0-IF004
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-authoring-ads.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash

export CP4BA_INST_GENAI_ENABLED="true"
export CP4BA_INST_GENAI_WX_APIKEY="...."
export CP4BA_INST_GENAI_WX_PRJ_ID="...."

export CP4BA_INST_ADS_GENAI_APIKEY="..."
export CP4BA_INST_ADS_GENAI_PRJ_ID="..."

_VV=26.0.1
_KK=26.0.0-IF001
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-authoring-ads-bai.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_VV=26.0.1
_KK=26.0.0-IF001
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-authoring-odm.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_VV=26.0.1
_KK=26.0.0-IF001
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-authoring-odm-bai.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash

export CP4BA_INST_GENAI_ENABLED="true"
export CP4BA_INST_GENAI_WX_APIKEY="...."
export CP4BA_INST_GENAI_WX_PRJ_ID="...."

export CP4BA_INST_ADS_GENAI_APIKEY="..."
export CP4BA_INST_ADS_GENAI_PRJ_ID="..."

_VV=26.0.4
_KK=26.0.0-IF004
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-authoring-baw-bai-ae-ads.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

#### BAW/WfPS/BAI/PFS Runtime envs

last test: 20260717
```bash
_VV=26.0.2
_KK=26.0.0-IF002
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-runtime-baw-bai.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

last test: 20260717
```bash
_VV=26.0.2
_KK=26.0.0-IF002
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-runtime-os-bai-pfs.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

last test: 20261123
```bash
_VV=26.0.5
_KK=26.0.0-IF005
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-runtime-opensearch-foundation.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

last test: 20260928
```bash
_VV=26.0.2
_KK=26.0.0-IF002
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-runtime-wfps-pfs.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```


#### Decision Runtime envs

```bash

export CP4BA_INST_GENAI_ENABLED="true"
export CP4BA_INST_GENAI_WX_APIKEY="...."
export CP4BA_INST_GENAI_WX_PRJ_ID="...."

export CP4BA_INST_ADS_GENAI_APIKEY="..."
export CP4BA_INST_ADS_GENAI_PRJ_ID="..."

_VV=26.0.1
_KK=26.0.0-IF001
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-runtime-ads.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash

export CP4BA_INST_GENAI_ENABLED="true"
export CP4BA_INST_GENAI_WX_APIKEY="...."
export CP4BA_INST_GENAI_WX_PRJ_ID="...."

export CP4BA_INST_ADS_GENAI_APIKEY="..."
export CP4BA_INST_ADS_GENAI_PRJ_ID="..."

_VV=26.0.1
_KK=26.0.0-IF001
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-runtime-ads-bai.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_VV=26.0.1
_KK=26.0.0-IF001
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-runtime-odm.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_VV=26.0.1
_KK=26.0.0-IF001
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-runtime-odm-bai.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

#### RPA Runtime envs

For definition of values in vars '..._STARTING_CSV' leave it empty if you are not sure about version.

Use only when absolutely necessary. StartinCSV versions may become unavailable within the selected channel.

##### RPA Unmanaged

Unmanaged RPA v3.3 deployment (must be deployed into namespace with Foundation services)
```bash
export CP4BA_INST_NAMESPACE="cp4ba-rpa-33"

_VV=26.0.2
_KK=26.0.0-IF002
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-runtime-rpa.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

Unmanaged RPA v3.4 deployment (must be deployed into namespace with Foundation services)
```bash
export CP4BA_INST_NAMESPACE="cp4ba-rpa-34"
export CP4BA_INST_RPA_CHANNEL="v3.4"
# export CP4BA_INST_RPA_STARTING_CSV="ibm-automation-rpa.v3.4.0"
export CP4BA_INST_RPA_VERSION="3.4.0"
export CP4BA_INST_MQ_FORCE_CHANNEL_VERSION="true"

# MQ channel: v3.9, startingCSV: ibm-mq.v3.9.2, mq ver: 9.4.5.1-r1
# MQ channel: v4.0-sc2, startingCSV: ibm-mq.v4.0.4, mq ver: 10.0.0.0-r3
# MQ channel: v4.0-sc2, startingCSV: ibm-mq.v4.0.5, mq ver: 10.0.0.5-r2
# MQ channel: v4.1, startingCSV: ibm-mq.v4.1.0, mq ver: 

export CP4BA_INST_MQ_CHANNEL="v4.0-sc2"
# export CP4BA_INST_MQ_STARTING_CSV="ibm-mq.v4.0.5"
export CP4BA_INST_MQ_VER="10.0.0.5-r2"

export CP4BA_INST_MQ_LICENSE_CODE="L-CXDB-XTZ9J8"
export CP4BA_INST_REDIS_VER="1.3.1"

# export CP4BA_INST_CS_STARTING_CSV="ibm-common-service-operator.v4.19.4"

_VV=26.0.2
_KK=26.0.0-IF002
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-runtime-rpa.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

##### RPA Managed

Managed RPA v3.4 deployment (must be deployed into an empty namespace)
```bash
export CP4BA_INST_NAMESPACE="cp4ba-rpa-34-managed"
export CP4BA_INST_RPA_CHANNEL="v3.4"
# export CP4BA_INST_RPA_STARTING_CSV="ibm-automation-rpa.v3.4.0"
export CP4BA_INST_RPA_VERSION="3.4.0"

export CP4BA_INST_MQ_FORCE_CHANNEL_VERSION="false"
export CP4BA_INST_REDIS_VER="1.3.1"

export CP4BA_INST_RPA_MANAGED="true"

# export CP4BA_INST_CS_STARTING_CSV="ibm-common-service-operator.v4.19.4"

_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-runtime-rpa-managed.properties
./cp4ba-install-rpa.sh -c ${CONFIG_FILE}
```


Managed RPA v3.4 deployment (must be deployed into an empty namespace)
```bash
export CP4BA_INST_NAMESPACE="cp4ba-rpa-34-managed"
export CP4BA_INST_RPA_CHANNEL="v3.4"
# export CP4BA_INST_RPA_STARTING_CSV="ibm-automation-rpa.v3.4.0"
export CP4BA_INST_RPA_VERSION="3.4.0"

export CP4BA_INST_MQ_FORCE_CHANNEL_VERSION="true"
# MQ channel: v3.9, startingCSV: ibm-mq.v3.9.2, mq ver: 9.4.5.1-r1
# MQ channel: v4.0-sc2, startingCSV: ibm-mq.v4.0.4, mq ver: 10.0.0.0-r3
# MQ channel: v4.0-sc2, startingCSV: ibm-mq.v4.0.5, mq ver: 10.0.0.5-r2
# MQ channel: v4.1, startingCSV: ibm-mq.v4.1.0, mq ver: 10.0.1.0-r1
export CP4BA_INST_MQ_CHANNEL="v4.0-sc2"
# export CP4BA_INST_MQ_STARTING_CSV="ibm-mq.v4.0.5"
export CP4BA_INST_MQ_VER="10.0.0.5-r2"
export CP4BA_INST_MQ_LICENSE_CODE="L-CXDB-XTZ9J8"
export CP4BA_INST_REDIS_VER="1.3.1" # workaround bug in REDIS operator (missing role 1.4.0)

export CP4BA_INST_RPA_MANAGED="true"

# export CP4BA_INST_CS_STARTING_CSV="ibm-common-service-operator.v4.19.4"

_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-runtime-rpa-managed.properties
./cp4ba-install-rpa.sh -c ${CONFIG_FILE}
```

Managed RPA v3.4 deployment (must be deployed into an empty namespace)
```bash
export CP4BA_INST_NAMESPACE="cp4ba-rpa-34-managed-redis140"
export CP4BA_INST_RPA_CHANNEL="v3.4"
# export CP4BA_INST_RPA_STARTING_CSV="ibm-automation-rpa.v3.4.0"
export CP4BA_INST_RPA_VERSION="3.4.0"
export CP4BA_INST_MQ_FORCE_CHANNEL_VERSION="true"

# MQ channel: v3.9, startingCSV: ibm-mq.v3.9.2, mq ver: 9.4.5.1-r1
# MQ channel: v4.0-sc2, startingCSV: ibm-mq.v4.0.4, mq ver: 10.0.0.0-r3
# MQ channel: v4.0-sc2, startingCSV: ibm-mq.v4.0.5, mq ver: 10.0.0.5-r2
# MQ channel: v4.1, startingCSV: ibm-mq.v4.1.0, mq ver: 10.0.1.0-r1
export CP4BA_INST_MQ_CHANNEL="v4.0-sc2"
export CP4BA_INST_MQ_STARTING_CSV="ibm-mq.v4.0.4"
export CP4BA_INST_MQ_VER="10.0.0.0-r3"
export CP4BA_INST_MQ_LICENSE_CODE="L-CXDB-XTZ9J8"
export CP4BA_INST_REDIS_VER="1.4.0"

export CP4BA_INST_RPA_MANAGED="true"

# export CP4BA_INST_CS_STARTING_CSV="ibm-common-service-operator.v4.19.4"

_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs26
CONFIG_FILE=${_PTC}/env1-runtime-rpa-managed.properties
./cp4ba-install-rpa.sh -c ${CONFIG_FILE}
```


#### Configuration Validation

##### v26

last validation: 20260717
```bash
./cp4ba-validate-configurations.sh -c ../configs26/env1-authoring-baw-bai-ae.properties
./cp4ba-validate-configurations.sh -c ../configs26/env1-authoring-baw-bai-nocpeinit.properties
./cp4ba-validate-configurations.sh -c ../configs26/env1-authoring-baw-bai.properties
./cp4ba-validate-configurations.sh -c ../configs26/env1-authoring-baw.properties
./cp4ba-validate-configurations.sh -c ../configs26/env1-authoring-baw-genai.properties
./cp4ba-validate-configurations.sh -c ../configs26/env1-authoring-wfps-pfs-bai.properties
./cp4ba-validate-configurations.sh -c ../configs26/env1-runtime-baw-bai.properties
./cp4ba-validate-configurations.sh -c ../configs26/env1-runtime-opensearch-foundation.properties
./cp4ba-validate-configurations.sh -c ../configs26/env1-runtime-os-bai-pfs.properties
```

##### v25.0.1

last validation: 20260717
```bash
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-authoring-baw-bai-onedb-ext.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-authoring-baw-bai-onedb-int-1000.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-authoring-baw-bai-onedb-int.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-authoring-baw-bai-pg17.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-authoring-baw-bai.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-authoring-baw-multi-db.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-authoring-baw.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-authoring-wfps-bai.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-authoring-wfps-pfs-bai.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-authoring-wfps-pfs.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-authoring-wfps.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-extdb-authoring-wfps.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-runtime-baw-bai-perf-test.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-runtime-baw-bai.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-runtime-baw-double-pfs.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-runtime-baw-double.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-runtime-baw-no-case.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-runtime-baw.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-runtime-opensearch-foundation.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-runtime-wfps-1000.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-runtime-wfps-bai.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-runtime-wfps-np.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-runtime-wfps-pfs-bai.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-runtime-wfps-pfs.properties
./cp4ba-validate-configurations.sh -c ../configs25.0.1/env1-runtime-wfps.properties
```

##### v25.0.0

last validation: 20260717
```bash
./cp4ba-validate-configurations.sh -c ../configs25/env1-baw2.properties
./cp4ba-validate-configurations.sh -c ../configs25/env1-baw-double.properties
./cp4ba-validate-configurations.sh -c ../configs25/env1-baw.properties
./cp4ba-validate-configurations.sh -c ../configs25/env1-demo-wfps-pfs-baw-liveinst.properties
./cp4ba-validate-configurations.sh -c ../configs25/env1-demo-wfps-pfs-baw.properties
./cp4ba-validate-configurations.sh -c ../configs25/env1-starter-all-but-adp.properties
./cp4ba-validate-configurations.sh -c ../configs25/env1-starter-only-baw.properties
```

### v25

#### Authoring envs

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.0
_KK=25.0.1
CONFIG_FILE=${_PTC}/env1-authoring-baw-bai.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.0
_KK=25.0.1
CONFIG_FILE=${_PTC}/env1-authoring-wfps.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.0
_KK=25.0.1
CONFIG_FILE=${_PTC}/env1-authoring-baw-multi-db.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.0
_KK=25.0.1
CONFIG_FILE=${_PTC}/env1-authoring-baw-bai-onedb-int.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

#### Runtime envs

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.0
_KK=25.0.1
CONFIG_FILE=${_PTC}/env1-runtime-baw-bai.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.0
_KK=25.0.1
CONFIG_FILE=${_PTC}/env1-runtime-wfps.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.0
_KK=25.0.1
CONFIG_FILE=${_PTC}/env1-runtime-wfps-np.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.0
_KK=25.0.1
CONFIG_FILE=${_PTC}/env1-runtime-wfps-1000.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.0
_KK=25.0.1
CONFIG_FILE=${_PTC}/env1-authoring-baw-bai-onedb-int-1000.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

#### Crash tests induced

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.0
_KK=25.0.1
CONFIG_FILE=${_PTC}/crash-tests/env1-authoring-baw-bai-crash-np-denyall.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```


## Different namespace for Environment, DB, LDAP 

Steps to create DB/LDAP in an external namespace.

File env1-extdb-authoring-wfps.properties is configured with different namespace for DB/LDAP.
```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.0
_KK=25.0.1
CONFIG_FILE=${_PTC}/env1-extdb-authoring-wfps.properties

#1. install dbms and self signed certificates (automatically creates support namespace if not exists)
./cp4ba-install-db.sh -c ${CONFIG_FILE}

#2. create DBs (must use -f to force db creation)
./cp4ba-create-databases.sh -c ${CONFIG_FILE} -w -f

#3. install environment
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

Same scenario with external DB/LDAP with a single DB
```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.0
_KK=25.0.1
CONFIG_FILE=${_PTC}/env1-authoring-baw-bai-onedb-ext.properties

#1. install dbms and self signed certificates (automatically creates support namespace if not exists)
./cp4ba-install-db.sh -c ${CONFIG_FILE}

#2. create DBs (must use -f to force db creation)
./cp4ba-create-databases.sh -c ${CONFIG_FILE} -w -f

#3. install environment
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

## v25 with fix-pack

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.1
_KK=25.0.1-IF001
CONFIG_FILE=${_PTC}/env1-authoring-baw.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.1
_KK=25.0.1-IF001
CONFIG_FILE=${_PTC}/env1-runtime-baw.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.1
_KK=25.0.1-IF001
CONFIG_FILE=${_PTC}/env1-authoring-baw-bai.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.1
_KK=25.0.1-IF001
CONFIG_FILE=${_PTC}/env1-runtime-baw-bai.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.1
_KK=25.0.1-IF001
CONFIG_FILE=${_PTC}/env1-runtime-baw-double.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.1
_KK=25.0.1-IF001
CONFIG_FILE=${_PTC}/env1-runtime-baw-double-pfs.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.1
_KK=25.0.1-IF001
CONFIG_FILE=${_PTC}/env1-runtime-baw-no-case.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.1
_KK=25.0.1-IF001
CONFIG_FILE=${_PTC}/env1-runtime-opensearch-foundation.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.1
_KK=25.0.1-IF001
CONFIG_FILE=${_PTC}/env1-authoring-wfps.properties
# NO problema certificato !!! ./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
# usare versione senza fix
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.1
_KK=25.0.1-IF001
CONFIG_FILE=${_PTC}/env1-runtime-wfps.properties
# NO problema certificato !!! ./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
# usare versione senza fix
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.1
_KK=25.0.1-IF001
CONFIG_FILE=${_PTC}/env1-authoring-wfps-pfs.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.1
_KK=25.0.1-IF001
CONFIG_FILE=${_PTC}/env1-runtime-wfps-pfs.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```


```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.1
_KK=25.0.1-IF001
CONFIG_FILE=${_PTC}/env1-authoring-wfps-bai.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.1
_KK=25.0.1-IF001
CONFIG_FILE=${_PTC}/env1-runtime-wfps-bai.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.1
_KK=25.0.1-IF001
CONFIG_FILE=${_PTC}/env1-authoring-wfps-pfs-bai.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.1
_KK=25.0.1-IF001
CONFIG_FILE=${_PTC}/env1-runtime-wfps-pfs-bai.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```

```bash
_PTC=/home/$USER/cp4ba-projects/cp4ba-installations/configs25.0.1
_VV=25.1.1
_KK=25.0.1-IF001
CONFIG_FILE=${_PTC}/env1-runtime-baw-bai-perf-test.properties
./cp4ba-one-shot-installation.sh -c ${CONFIG_FILE} -m -v ${_VV} -k ${_KK}
```


## Remove environments

```bash
./cp4ba-remove-namespace.sh -n cp4ba-baw-authoring-prod
./cp4ba-remove-namespace.sh -n cp4ba-baw-production

./cp4ba-remove-namespace.sh -n cp4ba-baw-authoring-bai-prod
./cp4ba-remove-namespace.sh -n cp4ba-baw-bai-production


./cp4ba-remove-namespace.sh -n cp4ba-wfps-authoring-bai-prod
./cp4ba-remove-namespace.sh -n cp4ba-wfps-bai-production

./cp4ba-remove-namespace.sh -n cp4ba-wfps-authoring-pfs-bai-prod
./cp4ba-remove-namespace.sh -n cp4ba-wfps-pfs-bai-production

./cp4ba-remove-namespace.sh -n cp4ba-wfps-authoring-pfs-prod
./cp4ba-remove-namespace.sh -n cp4ba-wfps-pfs-production

./cp4ba-remove-namespace.sh -n cp4ba-wfps-authoring-prod
./cp4ba-remove-namespace.sh -n cp4ba-wfps-production
```
