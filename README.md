## Exercise: Sentiment-aware conversational agent using Rasa
Author: Charuta Pande

#### ✔️ Prerequisites:
- Exercise on Basic NLP tasks

#### 🎯 Learning Goals:
- You know how to configure the NLU pipeline in a Rasa bot
- You know how to create training data (nlu/stories) and train a model in a Rasa bot
- You know how to design sentiment-aware responses

#### 📝 Instructions
- Clone/import this repository into your account and start codespaces.
- You can work on the tasks individually but the discussion should preferrably be done as a group.
- It is recommended to follow the sequence of the tasks.

### 0. Setup
Go to **Terminal** below and run the following commands one by one (copy-paste):

Install rasa, nltk and next_asyncio:
```
python -m pip install "rasa[spacy]==3.6.21" nltk nest_asyncio
```

The following is required to avoid errors related to 'pkg_resources':
```
python -m pip install setuptools==69.5.1
```

The following commands will download the NLTK lexicon in a local folder so that it can be used in the custom sentiment detector component.
```
mkdir -p ~/nltk_data
```
```
python -m nltk.downloader -d ~/nltk_data vader_lexicon
```
```
export NLTK_DATA="$HOME/nltk_data"
```

Finally, download the spacy's english language model for NLU tasks:
```
python -m pip install spacy==3.4.4
```
```
python -m pip install https://github.com/explosion/spacy-models/releases/download/en_core_web_md-3.4.1/en_core_web_md-3.4.1-py3-none-any.whl
```
#### Note: The above steps have to be repeated every time your Codespace restarts! 
<h3 style="color:blue;">Task: Complete the following steps to understand the current project</h3>

### 1. Understand the project structure
#### Main files in the current project:
- Refer to **sentiment_bot/domain.yml** to view the domain-specific information of the bot e.g., available intents, entities and responses
- Refer to **sentiment_bot/data/nlu.yml** to view the defined intents and the example training phrases for each
- Refer to **sentiment_bot/data/rules.yml** to view the defined rules
- Refer to **sentiment_bot/data/stories.yml** to view examples of dialogs that the bot uses for training
- Refer to **sentiment_bot/config.yml** to view the configuration details e.g., the NLU pipeline and the dialog policies
- All trained models are stored in the *sentiment_bot/models* folder
- Other files are not used in this project, but feel free to explore them 😉

#### Custom component in the current project:

- Refer to **sentiment_bot/components/sentiment.py**
- Refer to **sentiment_bot/config.yml** to see how this component is included in the pipeline
- Refer to **sentiment_bot/domain.yml** to see how the new entity "sentiment" can be used in conditional responses
- Refer to **sentiment_bot/stories.yml** to see how sentiment can be associated with training data

### 2. Train your Bot

- Go to the **Terminal**.
- Run the following commands on the command line one after the other (copy-paste):
```
cd sentiment_bot
```
```
rasa train
```

- Every time you train your bot, a new model will be created in the models folder. (This step takes some time and will display a lot of messages on the terminal.)

### 3. Chat with your Bot

#### Use RASA Chat Widget
1. In the **Terminal** below, start the bot by running the following command:
 ```rasa run -p 8080 --cors "*"```
 This will start the server that can be accessed from the browser externally.
2. Go to **Ports** tab next to **Terminal**, right click on port 8080, change its visibility to **Public**, and copy the forwarded address (URL).
3. Go to [Rasa Chat Widget Designer](https://chat-widget-docs.rasa.com).
4. Paste the URL from 2. above into `data-websocket-url` control.
5. Happy chatting 😉

<h3 style="color:blue;">Tasks:

1. Try conversations where bot says 'Hey! How are you?' and the user (you) responds by saying: "I am great", "I am sad", "I am not sure", etc.
2. Note down the confidence score for each of the utterances from the output on the Terminal. Did the chatbot response match the sentiment detected in the utterance(s)? If not, what will you update in the implementation?
3. Explain your understanding of how the sentiment entity is being used to enhance the bot's responses.</h3>

### 4. Understand bot's NLU Pipeline

#### 1. Understand the NLU pipeline (combined pretrained and domain-specific embeddings)
- Open the config.yml file and observe the NLU pipeline.
- Note the sequence of the components in the NLU pipeline.

#### 2. Run the NLU component
- Open the **Terminal**. Ensure the current directory is `sentiment_bot`. 
- If the rasa server is still running, stop it using Ctrl+C.
- Run the following command:
```rasa shell nlu --model ./models``` 
This will start only the NLU component of the bot using the latest model and you can test the bot's understanding without defining any dialogs.
- Try out different utterances and inspect the output of the NLU. 

<h3 style="color:blue;">Task: List down the phrases that you tried and the entities that were extracted. What types of entities were identified?</h3>

### 5. Create a Sentiment-aware Customer Service Bot

### The following steps will consume time as you will be training several components. Please be patient with your bot 😉.
#### Adapt the current project for the given case of Sunrise Group:

Refer to this example conversation:
```
Bot says: Hello!
Bot says: Could you please share your feedback on your stay in our hotel?
User says: (Enter one of the feedback phrases below - add more training phrases for positive/neutral/negative feedback)
Bot says: if positive - Thank you for your feedback! We are happy to serve you.
if negative - Thank you for your feedback! We will try to improve our service (optionally include service name).
if neutral - Thank you for taking the time to share your thoughts.
Bot says: Good bye and we hope to see you again.
```

Here are some training phrases for the intent "feedback" with annotations for the entity "service":
```
[Breakfast](service) was delicious.
[WiFi](service) was very slow.
Vegetarian [breakfast](service) was very limited.
I was very happy with my stay!
It was a horrible experience for me. I will never recommend this hotel!
It took very long to [park](service) my car.
The valet [parking](service) was very slow.
The [food](service) was great, I enjoyed the [special menu](service).
There were some interesting [drinks](service) at the [bar](service) which I had never tried before.
The location is great, very close to the city center.
#Add more...
```

1. Open domain.yml.
    - Go to the intent "feedback".
    - Add a new entity "service", examples: "parking", "food". Later you can add more custom entities like rating, date etc.
    - Add slots, corresponding type and mappings (refer to "sentiment" entity and its slot).
    - Adapt the utter_greet to welcome your customer (see the example conversation).
    - Add a new response to respond to the customer after they have given their feedback, e.g., utter_thank_you_feedback. Add a condition to detect the sentiment in the customer feedback and create different versions of responses (refer to utter_response_sentiment).
    - Adapt other responses as required to suit a customer service chatbot - see the example conversation.
    - *Remove unused details.*
    - Refer to https://rasa.com/docs/rasa/domain/ for more details.
2. Open data/nlu.yml. 
    - Adapt the greet intent by customizing the training phrases for a customer service chatbot.
    - Add more training phrases to the "feedback" intent to capture different kinds of feedback - positive, negative and neutral. Extend the training phrases provided above.
    - Include a domain-specific entity in the training data to train your bot to understand the service the customer is talking about. One example of such an entity is "service".
    - Add sufficient training data for both intents and entities for effective training.
    - **Avoid overlapping training data for the intents. This may lead to unpredictable results.**
    - *Remove unused details.*
    - Refer to https://rasa.com/docs/rasa/nlu-training-data for more details.
3. Open data/stories.yml
    - Adapt existing stories like "happy path", "sad path", "neutral path" etc. to suit a customer service chatbot. E.g.,replace the "mood_user" intent with "feedback", utter_response_sentiment with utter_thank_you_feedback, etc.
    - *Remove unused details.*
    - Refer to https://rasa.com/docs/rasa/stories for more details.

#### Train your bot
- Open the **Terminal**. Ensure the current directory is `sentiment_bot` and retrain the bot using the following command:
```rasa train```
Go to the Rasa widget and chat with your bot. If the interaction needs to be improved, you can add more stories.

#### Generate more stories
- An easier approach to create more training data and ensure correct interaction is to use the interactive feature of Rasa to chat with your bot and generate several different stories.
- Go to the **Terminal**. Ensure the current directory is `sentiment_bot` and run the following command:
```rasa interactive```
- Chat with your bot, enter the appropriate slot values and correct the bot's understanding if necessary.
- At the end of the interaction, a new story is automatically added to stories.yml.

#### Repeat the above steps until you are satisfied with your bot. Adapt the training data, definitions or pipeline configuration and retry. Every time you change data or configuration, remember to train the bot!

<h3 style="color:blue;">Task: Play the role of a happy/dissatisfied/neutral customer and interact with your sentiment-aware customer service bot.  Include the resulting conversations (most interesting) and your observations in your deliverable.</h3>