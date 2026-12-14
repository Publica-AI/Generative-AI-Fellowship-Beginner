# In-Class Task: Build Your Own Word Embedding Model

**Time:** 60 minutes · **Work in:** pairs or small groups

Train a Word2Vec model from scratch on the corpus below, then test what it learned.

## The Corpus

```python
corpus = [
    "the fans sang loudly when the striker scored".split(),
    "she switched her sim because the network kept dropping".split(),
    "the coach told the striker to shoot more".split(),
    "she used her phone to buy a data bundle".split(),
    "the new phone has a big battery and fast charger".split(),
    "airtel gave me free data after i bought airtime".split(),
    "the principal banned phone use in the classroom".split(),
    "my phone battery died so i plugged in the charger".split(),
    "she studied biology and chemistry for her exam".split(),
    "the ball hit the post and the keeper was lucky".split(),
    "the teacher gave the students homework in mathematics".split(),
    "the coach picked a new keeper for the next match".split(),
    "the coach trains the team on the pitch every morning".split(),
    "my airtime finished so i had to recharge".split(),
    "the students wrote their exam in the classroom".split(),
    "the students used their phone data to stream the match".split(),
    "he transferred airtime to his sister phone".split(),
    "the network was down so nobody could recharge".split(),
    "the keeper saved the penalty and the fans cheered".split(),
    "the network was slow so my data was not working".split(),
    "the keeper caught the ball before the striker could shoot".split(),
    "super eagles won the match at the stadium".split(),
    "i loaded airtime on my phone with a recharge card".split(),
    "the principal announced the exam timetable".split(),
    "the students carried their textbooks and uniform to school".split(),
    "the teacher taught biology to the senior students".split(),
    "the students read their textbooks in the library".split(),
    "i forgot my charger so my phone went off".split(),
    "the exam results were posted on the school notice board".split(),
    "mtn and glo both sell cheap data bundles".split(),
    "a late goal won the match for the super eagles".split(),
    "we watched the match with other fans at the viewing centre".split(),
    "my data bundle expired before the end of the month".split(),
    "the teacher took the students to the stadium for sports day".split(),
    "the teacher wrote the mathematics lesson on the board".split(),
    "the team scored three goals on a wet pitch".split(),
    "the keeper and the defenders protected the goal".split(),
    "our teacher marked the exam scripts last week".split(),
    "i bought data to browse on my phone".split(),
    "she passed mathematics and chemistry in her final exam".split(),
    "the striker scored a goal in the second half".split(),
    "the classroom was quiet during the exam".split(),
    "the fans filled the stadium to watch the match".split(),
    "i bought airtime to call my coach before the match".split(),
    "every student must wear uniform to school".split(),
    "recharge your phone and buy data before the bundle expires".split(),
    "the principal punished the students who missed assembly".split(),
    "the network in the village is very poor".split(),
    "the striker missed the penalty and the coach was angry".split(),
    "the principal spoke to the students at the assembly".split(),
    "the students were late to the classroom after break".split(),
    "the team travelled to the stadium for the final match".split(),
]
```

## Task 1: Explore the Corpus

Read through the sentences. What **topics** do they cover? List 4–5 key words for each topic.

## Task 2: Train the Model

Train a Word2Vec model with `vector_size=50`, `window=3`, `min_count=1`, `sg=1`, `epochs=200`, `seed=42`, `workers=1`.

Print the vocabulary size and the first 10 numbers of the vector for `"striker"`.

## Task 3: Test the Model

1. Find the top 5 neighbours of `striker`, `data` and `teacher`. Do they belong to the same topic?
2. **Predict first, then check:** will each pair score high or low?
   `striker`–`keeper`, `teacher`–`principal`, `data`–`airtime`, `striker`–`exam`, `teacher`–`airtime`
3. Ask the model for the vector of `"wifi"`. What happens, and why?

## Task 4: Reflect

In 3–5 sentences: What did your model learn well? What did it struggle with? What would it need to perform like a real-world model?

**Bonus:** Find a vector arithmetic query (`most_similar(positive=[...], negative=[...])`) that gives a sensible answer.
