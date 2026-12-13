---
title: "Week 12 Worklog"
menuTitle: "Week 12 Worklog"
date: 2026-09-20
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

## Weekly objectives {#week-12-objectives}

- Read a Dockerfile and trace how container images are built, run, and stored.
- Review how ECS runs tasks, maintains services, and routes traffic on Fargate.

## Work during the week {#tasks-for-the-week}

| Day | **Activity** | Start Date | Planned Completion | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Containers, images, and virtual machines** <br> - Compare containers sharing the host kernel with virtual machines that have their own guest operating systems. <br> - Follow the example that pulls `nginx:latest` from Docker Hub and checks the local cache with `docker images`. <br> - Distinguish the packaged application image from a runnable container created from it. | [14/09/2026](#monday-14092026) | 14/09/2026 | [Docker and container basics](https://000067.awsfcaj.com/3-containersanddocker/3.1-dockerbasic/) |
| Tue | **Reading a Dockerfile and runtime settings** <br> - Read the Nginx Dockerfile to identify the base image in `FROM` and where `COPY` places `index.html`. <br> - Follow `docker build` and see how mapping a host port to the container port makes the application reachable from a browser. <br> - Distinguish a volume for persistent or shared data from environment variables for runtime settings. | [15/09/2026](#tuesday-15092026) | 15/09/2026 | [Dockerfiles and container images](https://000067.awsfcaj.com/3-containersanddocker/3.2-containerimage/) |
| Wed | **Publishing images to Amazon ECR** <br> - Review how the lab creates separate frontend and backend repositories. Identify how the URI and tag select an image version. <br> - Follow Docker authentication to ECR, tagging with the repository URI, and `docker push`. Check the resulting tag in the image list. <br> - Compare pulling a specific tag with using a lifecycle policy to expire old images. | [16/09/2026](#wednesday-16092026) | 16/09/2026 | [Pushing Docker images to ECR](https://000015.awsfcaj.com/8-push-image/8.1-use-ecr/) |
| Thu | **Clusters, task definitions, and ECS services** <br> - Read the backend task configuration and identify the image, container port, and resource settings. <br> - Describe the relationship between a cluster, a task definition, a running task, and a service. Identify the role of container instances with EC2 capacity. <br> - Review **Desired tasks** and explain what ECS does when the running count falls below it. | [17/09/2026](#thursday-17092026) | 17/09/2026 | [Backend task definition](https://000016.awsfcaj.com/6-create-task-definition/6.1-backend-task-definition/) <br> [ECS service configuration](https://000016.awsfcaj.com/8-create-ecs-services/8.1-rolling-service-scaling-with-backend/) |
| Fri | **Choosing Fargate and sketching the architecture** <br> - Read the Fargate example to identify task CPU, memory, subnet, and log group. Compare it with ECS on EC2, where the team also manages container hosts. <br> - Sketch user traffic through an ALB to an ECS service and its tasks, with images from ECR and logs in CloudWatch. <br> - Review how the lab attaches the service to the ALB and raises desired count to run more tasks. | [18/09/2026](#friday-18092026) | 18/09/2026 | [Deploying containers with Fargate](https://000067.awsfcaj.com/5-amazonecsandawsfargate/) <br> [ALB and ECS service](https://000067.awsfcaj.com/6-alb/) |
| Sat | **CloudThinker × FCAJ Prove It, Day 03: OPERATE · Prove It Arena** <br> - Compete in the event with Team **HCM15 (Tyrex)** <br> - Perform a rapid review of an unfamiliar cloud environment and respond to an incident inject under time pressure <br> - Divide team roles, build an Environment Map, test competing hypotheses, collect timestamped evidence, and construct a Causal Graph <br> - Complete the **Investigation Dossier** and Final Defence while practising the **Agentic Cloud Operator** skill <br> - The Day 03 result was below the team's expectations, highlighting improvements needed in role assignment, time management, evidence verification, and defence <br> - Based on the combined performance across all three days, receive the award **Most Impressive Submission from Ho Chi Minh City** | [19/09/2026](#saturday-19092026) | 19/09/2026 | [Event report]({{< relref "/4-EventParticipated/4.1-Event1#day-03--operate--prove-it-arena" >}}) <br> [Luma event listing](https://luma.com/362tn8vt) |

## Weekly results {#week-12-achievements}

- Traced a container from the Dockerfile to an image in ECR and a task on ECS Fargate.
- At the Prove It defense, the team presented its findings with an environment map and evidence timestamps.

### Daily notes

#### Monday (14/09/2026)

- Distinguish a packaged image from a running container created from it.
- Compare a shared host kernel with a virtual machine’s separate guest operating system.

#### Tuesday (15/09/2026)

- Read the example Nginx Dockerfile to identify the base image and copied files.
- Distinguish port mapping, environment variables, and volumes by what they control.

#### Wednesday (16/09/2026)

- Trace authentication, tagging, and pushing an image to ECR.
- Use the repository URI and tag to identify the intended version for deployment or pull.

#### Thursday (17/09/2026)

- Read a task definition for its image, port, and resource settings.
- Explain how an ECS service maintains the desired number of tasks in a cluster.

#### Friday (18/09/2026)

- Trace traffic from an ALB through an ECS service to a Fargate task.
- Identify image and log destinations and the host management differences from ECS on EC2.

#### Saturday (19/09/2026)

- Work with HCM15 to map the environment, gather timestamped evidence, and defend findings in the Final Defence.
- The team completed the Investigation Dossier and received the **Most Impressive Submission from Ho Chi Minh City** award for the combined results.

### Practice notes

#### Trace the container and request paths

Follow the Dockerfile to the image in ECR, then through the task definition, ECS service and Fargate task. For user traffic, follow the ALB to the service and task. [Prove It records]({{< relref "/4-EventParticipated/4.1-Event1" >}})

#### Example Nginx update

Suppose I change index.html. I would check whether the Dockerfile copies it into the image, which repository and tag were built, and which image the running task uses. If the browser shows the old page, I would also check where the ALB sends traffic. The expected image in the repository, the running task revision and the traffic destination are three separate observations.

{{< worklog-navigation >}}
