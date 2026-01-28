# PHAME PG



## Getting started

This repo is meant for developing the PHAME agentic model for engineering part design automation. 

### To create the approprate environment, run:

```
conda env create -f environment.yml
conda activate phame
```

OR

If you would rather work with venvs read the directions in install-venv-requirments.sh

```
/usr/local/python12 -m venv .env
source install-venv-requirments.sh 
```

### Setup PORTKEY on your system to authenicate with OPAL

Follow directions to Create a Portkey API Key at: 
https://jhuapl.enterprise.slack.com/docs/T01BQG1SGSV/F098P9R3AL9

```
export PORTKEY_BASE_URL="https://aigateway.jhuapl.edu/v1"
export PORTKEY_API_KEY=[YOUR KEY]
```

If useful to the developer, there is a shell script helper template at set_portkey_env_var.sh.template

See: https://gitlab.jhuapl.edu/phame/PHAME-PG/-/blob/main/install-venv-requirements.sh?ref_type=heads

Rename to set_portkey_env_var.sh and execute like

```
source set_portkey_env_var.sh
```

### Make a configuration file the used the form of configs/test_portkey.yml


You can select any model from 
https://status.livelab.jhuapl.edu/status/opal-models


### To run the RAG embedding code, do:

```
python rag_utils/build_rag.py --pdf_dir DIR_OF_PDFS --config YOUR_CONFIG
```

For opal portkey credentials, go to [APL's Portkey URL](http://aiportal.jhuapl.edu/). Go to "Getting Started", and generate a key. Export your portkey api and base URL:


