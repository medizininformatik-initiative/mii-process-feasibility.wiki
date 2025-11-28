Deploying the report process plugin to the DSF involves copying the process jar-file and configuring environment variables for the business process engine (BPE).

## Prerequisites

- A DSF installation of version 1.0.0 or higher. An installation guide can be found [here](https://dsf.dev/stable/maintain/install.html).


## Deployment

- Add the [mii-process-feasibility-1.0.0.10.jar](https://github.com/medizininformatik-initiative/mii-process-feasibility/releases/download/v1.0.0.10/mii-process-feasibility-1.0.0.10.jar) to the DSF BPE folder `/opt/bpe/process`:

  ```
   wget https://github.com/medizininformatik-initiative/mii-process-feasibility/releases/download/v1.0.0.10/mii-process-feasibility-1.0.0.10.jar
  ```

- Make sure the process is readable by the bpe user or group, for example by executing:  
 
    ```
    sudo chmod 440 mii-process-feasibility-1.0.0.10.jar
    sudo chown root:bpe mii-process-feasibility-1.0.0.10.jar
    ```
    
- Modify the process exclude config in `/opt/bpe/docker-compose.yml`
    - **DIC:**
    ```yaml
           DEV_DSF_BPE_PROCESS_EXCLUDED: |
             medizininformatik-initiativede_feasibilityRequest|1.0
    ```
    - **HRP:**
    ```yaml
           DEV_DSF_BPE_PROCESS_EXCLUDED: |
             medizininformatik-initiativede_feasibilityExecute|1.0
    ```

    _Additional processes may be listed in your process exclude config._


## Configuration 

- The configuration of the feasibility process is described [here](Process-Feasibility-Configuration-v1.0.x.x).
