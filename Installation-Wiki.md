#### 1. Clone this repository

#### 2. Run this command:

`docker build -t distributed-llms-server .`

`docker run -p 5000:5000 -p 5506:5506 distributed-llms-server`

Notes: this will take a quite long time, since it will download [2.83GB of GGUF Llama2 Model](https://huggingface.co/TheBloke/Llama-2-7B-Chat-GGUF/tree/main).

#### 3. After successfully built, type [http://localhost:5006/server](http://localhost:5006/server) on the browser to run the main program with Panel HoloViz

#### 4. For API that will be consumable from NodeJS App, it will active on [http://localhost:5000/api/v1/llms](http://localhost:5000/api/v1/llms), sample to use API on this [Postman API Documentation folder Python](https://www.postman.com/nrmld/workspace/hyperhire-distributed-llm-assignment-noor-maulida/folder/158398-ee565332-2fe8-4a11-a5f3-ac7236d8db2a?action=share&source=copy-link&creator=158398&ctx=documentation) 
<img width="522" alt="Screen Shot 2024-08-09 at 02 37 07" src="https://github.com/user-attachments/assets/d55a8d01-cc5c-46a2-b593-da8824517cfd">
