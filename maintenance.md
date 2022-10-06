## Monitoring tasks
  - check for latest data
  - check for data accuracy
  - check for latest camera images
  - check for available disk space
  - check for running processes
## Maintenance tasks
  - clean the rain bucket (once per year)
  - clean the water temperature sensor (once per year)
  - clean the camera lenses (once per year)
  - clean the ultrasonic sensor (once per year)
## Troubleshooting
  - data collection machine is not responding
  - data aggregation machine is not responding
  - envoy loses connection to iss
  - data collection process fails
  - web site not updated
  - disk full

## envoy loses connection to iss

Reset the envoy by changing channel 1 then back:
```
sudo /etc/init.d/weewx-multi stop envoy
sudo /opt/weewx/bin/wee_device /etc/weewx/envoy.conf --set-transmitter-type=1,1,1,1
sudo /opt/weewx/bin/wee_device /etc/weewx/envoy.conf --set-transmitter-type=1,0
sudo /etc/init.d/weewx-multi start envoy
```
