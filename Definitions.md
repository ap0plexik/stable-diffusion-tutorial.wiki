If you're new to all of this AI stuff, here are some terms that you will probably need defined. These are not technical descriptions, just the basics to get you going. Remember "SD" means "Stable Diffusion"

### AI
WTF is AI? It's actually not that hard to understand if you get the nerds out of the way. 

Most computer programs are written like this: 
```
if the user types "cat":
     draw a picture of a cat

if the user types "brown cat":
     draw a picture of a brown cat
```
This is way too simple to handle word from humans. Somebody would have to write an "if" for every possible way people could word a description, which is totally impossible bc humans can't spell and sometimes ask for really werid stuff.

So, in their pursuit of better cat pictures, somebody smarter than you and me said "How about we just show the computer a bunch of cat pictures, then let it figure out what a cat is on its own?"

So they did just that. They showed the computer cat pictures and then they told it to look at random image and say if it was a cat or not.  At first computer sucked, but the smart people whupped it every time it was wrong, so it got better. 

Then they did this with tons of words and tons of pictures and the computer got good at it.

Now, they just say, "make me a picture of a depressed chicken pedaling a bicycle on the M25" and makes something like this:





### Model
A model is basically an AI. This is basically what Stable Diffusion is - a bunch of mystical algorithms that decide what image to generate based on the text you input.

### Checkpoint
For our purposes, this is a mod for Stable Diffusion. People can train a Model for a specific purpose (like making really good pixar toons or cyberpunk cityscapes). After a Model gets trained there are save points that can be exported and shared. These are called "checkpoints." The most common file extensions you'll see are `.ckpt`, or `.safetensors`.  In Stable Diffusion WebUI they are used the same.

### Prompt
Prompts are just the input text that you give any chat-based AI, like ChatGPT or Stable Diffusion.  Note that there are two types used in SD: Positive and Negative Prompts.  Use the Negative prompts. You'll get better results bc the AI won't be dreaming up weird crap nobody really wants.

 