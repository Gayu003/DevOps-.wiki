# Q3:Prometheus

1)Download and install Prometheus in the Ubuntu VM 

## Download Prometheus
wget $PROMETHEUS_URL

![Screenshot from 2023-12-07 23-01-04](https://github.com/Gayu003/DevOps-/assets/112078975/e766a2bd-fe16-4ff8-ba6b-40ab3f6664e7)


2)Configure Prometheus to scrape basic metrics from the machine itself. 

prometheus --config.file=prometheus.yml

![Screenshot from 2023-12-07 23-10-42](https://github.com/Gayu003/DevOps-/assets/112078975/02b32e47-80d5-4afc-925b-830417a86541)



![Screenshot from 2023-12-07 23-00-49](https://github.com/Gayu003/DevOps-/assets/112078975/2bf972ad-33fe-42ff-80f9-59b968a92eb4)

3)Confirm that Prometheus is up and running by accessing its web interface

![Screenshot from 2023-12-07 23-09-56](https://github.com/Gayu003/DevOps-/assets/112078975/364c43b0-79d9-4941-80d6-61839d7e9a1f)


![Screenshot from 2023-12-07 23-01-12](https://github.com/Gayu003/DevOps-/assets/112078975/f1b444fe-bd6b-4c89-8c82-8a9dcbc0135b)

4)Check the "Targets" page to ensure that Prometheus is successfully scraping metrics. 


![Screenshot from 2023-12-07 23-10-56](https://github.com/Gayu003/DevOps-/assets/112078975/644c1a18-0d5e-4518-80b2-80de919bf047)


