### Installation from release

#### Local grafana
```bash
cd /var/lib/grafana/plugins
wget https://github.com/CorpGlory/grafana-progress-list/archive/v1.0.7.zip
unzip v1.0.7.zip
sudo service grafana restart
```

#### Docker
```bash
docker run \
  -d \
  -p 3000:3000 \
  --name=grafana \
  -e "GF_INSTALL_PLUGINS=https://github.com/CorpGlory/grafana-progress-list/archive/v1.0.7.zip;corpglory-progresslist-panel" \
  grafana/grafana
```

### Installation from source</h3>

Go to plugins directory:
```bash
cd /var/lib/grafana/plugins
git clone https://github.com/CorpGlory/grafana-progress-list.git
cd grafana-progress-list
npm install
npm run build
```

* Local grafana:
`sudo service grafana restart`
* Grafana in docker:
`docker restart <grafana-container>`
