Q2:Containerization and Orchestration | Docker 

1)Download and install Docker in the Ubuntu VM
sudo apt install docker-ce docker-ce-cli containerd.io
sudo systemctl start docker
sudo systemctl enable docker

![Screenshot from 2023-12-07 20-30-23](https://github.com/Gayu003/DevOps-/assets/112078975/07714b10-bfc6-48da-acfd-fdf1ce98d75d)

2)Create an account in DockerHub with the personal email ID

![Screenshot from 2023-12-07 20-25-57](https://github.com/Gayu003/DevOps-/assets/112078975/0540464d-fbd8-4b07-be94-279d7fc71258)

3)      a. Pull the image called alpine
        b. Tag the alpine image with your register_number
        c. Push the new image to the dockerhub 
docker pull alpine


docker tag alpine selvagaythri/73772114201:latest
docker push selvagaythri/73772114201:tag


docker pull alpine
![Screenshot from 2023-12-07 20-30-48](https://github.com/Gayu003/DevOps-/assets/112078975/abeeb973-2441-4458-ace6-dbc7e5e35d03)

docker tag alpine selvagaythri/73772114201:latest
![Screenshot from 2023-12-07 21-57-35](https://github.com/Gayu003/DevOps-/assets/112078975/7b267ee1-7d10-40c1-afea-d4e7c96b96c8)

docker push selvagayathri/alpine-image:v1.0
![Screenshot from 2023-12-07 22-05-16](https://github.com/Gayu003/DevOps-/assets/112078975/ef3d209f-4d11-4784-b2fb-39afa7f17834)




