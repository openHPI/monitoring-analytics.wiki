1. Clone the repository
    ```bash
    git clone https://github.com/openHPI/monitoring-analytics
    cd monitoring-analytics
    ```

1. Create the socket file for morgoth
    ```bash
    touch config/kapacitor/morgoth-socket
    ```

1. Deploy the service using `compose` by executing 
    ```bash
    docker-compose up
    ```
    or deploy a `stack`
    ```bash
    docker stack deploy -c docker-compose.yml monitoring-dashboard
    ```

1. Confirm that all services started up properly by running
    ```bash
    docker service ls
    ```
    The output should look something like this:

    | ID           | NAME                                     | MODE       | REPLICAS | IMAGE                              | PORTS               |
    |--------------|------------------------------------------|------------|----------|------------------------------------|---------------------|
    | m0af9u36557o | monitoring-dashboard_kapacitor           | replicated | 1/1      | kapacitor:latest                   | *:9092-&gt;9092/tcp |
    | w578dxwvxpj6 | monitoring-dashboard_mongo               | replicated | 1/1      | mongo:latest                       |                     |
    | w1izm80n48ky | monitoring-dashboard_monitoring-backend  | replicated | 1/1      | friedow/monitoring-backend:latest  | *:8082-&gt;3000/tcp |
    | rhkkd1n1bbv2 | monitoring-dashboard_monitoring-frontend | replicated | 1/1      | friedow/monitoring-frontend:latest | *:8081-&gt;8080/tcp |
    |ys7exj4onmwi  | monitoring-dashboard_morgoth             | replicated | 1/1      | maximilianvoelker/morgoth:latest     |*:6767->6767/tcp


    Important: `Replicas` must be 1/1 for each entry.

---
<div align="center">
<a href="https://github.com/openHPI/monitoring-analytics/wiki/Installation">Installation ◀️</a><a href="https://github.com/openHPI/monitoring-analytics/wiki/Installation%3A%20Configuration">▶️ Installation: Configuration</a>
</div>
