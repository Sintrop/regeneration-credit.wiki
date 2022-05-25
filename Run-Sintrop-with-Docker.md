## Clone the [Repository](https://github.com/Sintrop/core-contracts)

```
git clone git@github.com:Sintrop/core-contracts.git
```

Result

![image](https://user-images.githubusercontent.com/38266228/170302841-f3eb8f99-6f31-475a-990c-7c7dfeb8fa30.png)

## Build project

- First enter to the project
  ```
    cd core-contracts/
  ```

- Build the project
  ```
   docker-compose up -d --build
  ```
  - This process will install automatically:
    - Truffle
    - Ganache

  Response
  ![image](https://user-images.githubusercontent.com/38266228/170305494-1fcb7260-31cb-4d5f-988a-7dc629b81508.png)


- Now you have the project running! Check it with
  ```
  docker-compose ps
  ```
  ![image](https://user-images.githubusercontent.com/38266228/170305596-9e1c8a02-6a19-4379-960e-e8c3b8e16f76.png)

## Enter to the container

- To the to the container run
  ```
   docker exec -it SINTROP-APP bash
  ```
- Run
  ```
  npm install`
  ```

## Run specs to check configurations

- To run the specs run
  ```
  truffle test
  ```
  - Is expected to run spec with sucsess
  ![image](https://user-images.githubusercontent.com/38266228/170306955-d4778937-9ed8-41a6-a602-c64b73494f31.png)

