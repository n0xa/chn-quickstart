# CHN Quickstart

Tools and helper scripts for use when spinning up a new CHN instance.  Full
documentation [here](https://communityhoneynetwork.readthedocs.io/en/stable/)

## 'Quickstart' or 'Documentation is for Chumps'

Install procedure:

* Install docker & the docker compose plugin (Compose V2)
* Ensure python3 & pip3 are available
* `python3 -m pip install -r requirements.txt`
* Clone the [latest release](https://github.com/n0xa/chn-quickstart/releases/latest) repository and `cd` into it
* `./guided_docker_compose.py`
* `docker compose up -d`
* `./bootstrap.sh` (to provision hpfeeds credentials)
* Set `CHN_APIKEY` in `config/sysconfig/seckc_mhn_api.env` (create an API key
  in the CHN-Server web UI), then `docker compose restart seckc-mhn-dashboard-api`

Presuming an AWS Ubuntu instance:

* `sudo apt update && sudo apt upgrade -y && sudo apt install -y docker.io docker-compose-plugin jq python3 python3-pip && sudo python3 -m pip install -r requirements.txt && sudo usermod -aG docker ubuntu && sudo systemctl enable docker && sudo reboot`
* `sudo git clone -b v2.0 https://github.com/n0xa/chn-quickstart.git /opt/chnserver && sudo chown -R ubuntu:docker /opt/chnserver`
* Run `cd /opt/chnserver && ./guided_docker_compose.py`
* Run `docker compose up -d`
* Run `./bootstrap.sh` (to provision hpfeeds credentials)

## Optional sidecar services

The guided generator can optionally append three extra services to your
`docker-compose.yml`:

* `hpfeeds-cif` (ax0n/hpfeeds-cif:1.9.1) — ship events to a remote CIFv3 server
* `hpfeeds-logger` (ax0n/hpfeeds-logger:2.2.0) — log events to a local file
* `chn-intel-feeds` (ax0n/chn-intel-feeds:1.9.1) — pull intelligence feeds
  from a remote CIF instance

These are **not** part of the reference production stack and are untested in
production; enable them only if you need the integration.

Note: container names follow Compose V2 conventions for a project named
`chn-quickstart`, e.g. `chn-quickstart-chnserver-1`,
`chn-quickstart-mongodb-1`.