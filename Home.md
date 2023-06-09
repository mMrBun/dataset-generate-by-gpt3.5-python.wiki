Welcome to the DatasetGenerate wiki!

# 参数支持
--api_key    OpenAI API-KEY 可以在[这里](https://platform.openai.com/account/api-keys)进行创建

--generalization_index    泛化指数，指数越高数据集的多样性就越高

--generalization_basic    泛化基数1-20，默认为10，最终是泛化指数乘以泛化基数来控制多样性

--topic    数据集的主题

--number_of_dataset    要生成的数据集数量

--dataset_output_path    数据集保存路径

--proxy    访问OpenAI的代理

--tokenBudget    预算，单位是美元，如果在生成过程中超出了预算会保存最后一条数据集后退出程序

