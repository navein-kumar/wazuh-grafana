```
1# connect opensearch connector and create dashboard 
2# create service account get api key, dashboar id and run below cmd download pdf report
3# Report link config: http://ipadress:8686/api/v5/report/adblq4x?apitoken=glsa_7LWa80qdRyhDrkqSFbE4QTKwt1BXEI5v_c25dd4e6
```

```

docker run --rm --network grafana_net -v /root/graffana:/out \
  izakmarais/grafana-reporter:latest \
  -ip grafana:3000 -ssl-check=false -grid-layout -cmd_enable -cmd_apiVersion v5 \
  -cmd_apiKey glsa_7LWa80qdRyhDrkqSFbE4QTKwt1BXEI5v_c25dd4e6 \
  -cmd_dashboard adblq4x \
  -cmd_ts 'from=now-24h&to=now' \
  -cmd_o /out/wazuh2.pdf
```
