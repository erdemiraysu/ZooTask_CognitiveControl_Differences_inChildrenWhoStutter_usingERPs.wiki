## Context of chatGBT: Transformer model
![IMG_3665 2](https://github.com/erdemiraysu/ZooTask_CognitiveControl_Differences_inChildrenWhoStutter_usingERPs/assets/61121277/5bd991a1-4c08-4fec-8fb3-4f6668142d3e)



* **Tokens**: words described as numbers, for example, cat is 42
* **Embeddings**: The semantic context between words, the vectors so that for example cat would be close to lion. You need to get the whole context into account. The General purpose learning, attention. King is compared to all other tokens, 

"I am the King of the world". (the and world changes the meaning of king). 3 vectors need to be brought together. You can take the average. Weighted average, so move the representation of king a bit. Choosing the worlds important to it. 

"King me in checkers". The model will move king to a different space in this case, because of me and checkers. 

* **Hidden States**: How many artificial Neurons?: Using attention moving them around. They also have a feedforward model. After everything shifts we do attention again and it shifts even a bit more. Have a memory. The more stacks it has the more reasoning, it can know more. But it can get huge, cost comes in. (overfitting). The hidden layers (hidden stacks) contain the internal representations of the input data. 

* **The decoder stack** is responsible for generating the next word or prediction based on these representations.

* **Autoregressive**: Then it gives the Probability distribution all the subsequent tokens. You normally choose the highest probability (dull). 
***

