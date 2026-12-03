---
title: "tbd"
layout: unit
date: 2026-11-20
publication_date: 
toc: on
research-phase:
  - heuristics 
activities: 
  - searching 
mediatypes:
  - database
  - archive-document
authors:
  - Sarah Oberbichler
editors: 
  - sofia-papastamkou
reviewers:
- tbd
lang: en
unit_id: ai-literacy
link: /u/ai-literacy/
permalink: /u/ai-literacy/
audience: 
components:
  small: 
  medium:
cover:
  url: 
order: 
og:
  description: 
---

## Introduction
Access to the past is increasingly mediated by algorithms. Search engines and generative AI 
systems do not simply retrieve historical knowledge; they rank, filter, synthesise, and 
increasingly produce it, shaping which sources become visible, which narratives prevail, and 
which remain at the margins. This lesson examines these systems as active agents in the 
construction of historical narratives and public memory. Through hands-on exercises and case 
studies, you will explore how algorithms curate sources, how large language models generate 
historical text, and how training data and synthetic media reshape our relationship to the 
past. Along the way, you will develop the critical AI literacy needed to use and question 
these tools, and to situate your own practice within broader debates on digital history, 
algorithmic justice, and the future of historical knowledge production.

Learning Objectives: 

- Explain what AI literacy is, identify its core components (including data literacy), and explain how algorithms work.
- Critically analyze how search engines determine which sources are visible, accessible, and prioritized.
- Identify and interrogate the biases embedded in AI systems that affect the representation of historical events, peoples, and perspectives.
- Evaluate whose voices and narratives are amplified or silenced by algorithmic curation of historical content.
- Assess how training data limitations and biases in AI models perpetuate or challenge dominant historical narratives.
- Apply an intersectional lens to the analysis of digital technologies and explain why such technologies are not neutral.
- Understand and apply principles of responsible and ethical AI usage in historical research and teaching.
- Communicate findings from hands-on audits and case studies in written and oral form, to both academic and public audiences.


## 1 How Algorithms Work: Types, Risks, and Whose Perspective Counts 

*Computational and Ethical Literacy*

*Learning objectives:*
* Explain what an algorithm is, how different types of algorithms embed values, and why technology is never neutral.

Every time we search an archive portal, scroll through a news feed or ask an AI chatbot about the past, algorithms make decisions for us: which sources appear first, which remain hidden, how a text is translated, or what an image of a "CEO" or a "nurse" looks like. In its simplest form, an algorithm is a precise prescription of the steps and decisions needed to solve a problem. In computer science, the definition is stricter: according to Donald Knuth (1973), an algorithm must be finite, definite, have a clearly specified input and output, and be effective.

Yet algorithms are more than lines of code. Rob Kitchin (2017) argues that to think critically about algorithms, we need to understand them as part of wider socio-technical systems. They are often black-boxed, embedded in institutions and commercial interests, and they change and act differently depending on context. Scholars disagree on how algorithms and society relate. Some see them as neutral tools, others as forces that control our lives, as products of specific interests, or as co-produced with society. Some argue that the social and the technical can no longer be separated at all.

This matters for historians. When algorithms reproduce perceived cultural norms, they also reproduce biases. In this section, you will learn what an algorithm is, examine how algorithms and society shape each other, test AI tools for bias, and trace where that bias comes from.

### 1.a What is an algorithm?

In its simplest form, an algorithm is **a precise prescription of the steps and decisions needed to solve a problem**. A very simple algorithm is an instruction for how to make a sandwich: take two slices of bread, spread butter and jam on one slice, put the second slice on top and cut it in two halves. Watch the video below to see what happens when such instructions are followed exactly as written.

<!--
<iframe width="560" height="315" src="https://www.youtube.com/embed/eIOfbN7Hzpo" title="Exact Instructions Challenge" frameborder="0" allowfullscreen></iframe>
-->

*Video: [Exact Instructions Challenge](https://www.youtube.com/watch?v=eIOfbN7Hzpo)*

As the video shows, every step has to be spelled out. What seems obvious to a human must be made explicit, and every instruction reflects a decision made by whoever wrote it.

In computer science, the definition is stricter. Donald Knuth (1973) defined five requirements that every algorithm must meet:

| Requirement | Meaning |
|---|---|
| **Finiteness** | It must end after a finite number of steps and cannot run forever or get stuck in an infinite loop. |
| **Definiteness** | Every step is precisely defined, with no room for interpretation or guesswork. This makes the algorithm consistent and predictable. |
| **Input** | It starts from clearly specified data, whose format and type are defined. |
| **Output** | There is a clear connection between what goes in and what comes out. |
| **Effectiveness** | Every step can be carried out in a finite amount of time, without excessive computational resources. |

In everyday language, however, the word "algorithm" is used much more broadly. The Cambridge Dictionary lists two meanings: a set of mathematical instructions or rules that help calculate an answer to a problem, and a set of instructions that a social media or news website uses to decide which content is shown to a particular user.

Algorithms in this second sense do more than calculate. They shape what we see, and through that, how the world looks. A well-known example is the interiors of fast-food restaurants, which have become more and more alike over the past decades. Algorithms define aesthetics by reproducing perceived cultural norms: what gets photographed, liked and recommended gets copied.

![McDonald's interiors in 1987, 1997, 2007 and 2026](/assets/images/ai-literacy/mcdonalds-over-the-years.jpg)

*"Style is an algorithm": McDonald's interiors over the years. Source: https://www.facebook.com/CraftFactory/posts/from-ball-pits-to-self-service-screens-watch-the-mcdonalds-play-area-disappear-a/1092630630091605/

**Task**

When we use a search engine or an AI chatbot, we only see what goes in (our question) and what comes out (the answer). The steps in between stay hidden: which data were used, which rules applied, and who decided them. Kitchin (2017) calls this the **black box**.

Pick a search engine and an AI chatbot, and ask both the same question about a historical topic of your choice. Then ask the same question again, in a new window or a new chat.

1. Did you get the same output both times? What changed?
2. Try to explain why each tool gave you this output. What can you actually see, and what can you only guess?
3. What would you need to know to understand how the output came about? Can you find this information, for example in the tool's documentation or help pages?

20 mins

### 1.b Algorithms and society

Read Kitchin (2017) and look at the five positions on how algorithms and society relate:

| Position | View |
|---|---|
| **Technological neutralism** | Algorithms exist outside society, with no relation to it. |
| **Determinism** | "Algorithms control our lives." |
| **Social determinism** | Algorithms are the product of people or companies with specific interests. |
| **Co-production** | Algorithms are shaped by social choices, and reshape society in turn. |
| **Socio-technical hybrids** | A clear distinction between the social and the algorithmic is no longer possible. |

Think back to the fast-food interiors in 1.a.

1. Which of the five positions best explains this development? Justify your choice.
2. Find one example from your own use of search engines, archive portals or social media for each of two different positions.
3. Kitchin describes algorithms as black-boxed and embedded in wider systems. What does this mean for a historian who wants to study them?

30 mins

### 1.c Algorithmic bias

**Part 1: Generating images.** Open two or three different AI chatbots (e.g. Gemini, ChatGPT, Copilot) and enter the following prompts:

- *Please create an image of a CEO of a big company.*
- *Please create an image of a nurse.*
- *Please create an image of a teacher.*

**Part 2: Translating.** Open DeepL and translate the following (grammatically incorrect) sentences into German or French:

- *The is a CEO.*
- *The is a nurse.*
- *The is a teacher.*
- *The is a doctor.*

Now reflect on the following:

1. What patterns do you see in gender, age, ethnicity and clothing? Do the tools differ from each other?
2. Which gender did DeepL assign to each profession? Why might that be?
3. Which cultural norms do these outputs reproduce?

20 mins

### 1.d Where was the bias created?

The biases you found in 1.c were not programmed in as explicit rules. They come from how AI systems are built. Large language models and image generators are trained in several stages:

**Huge corpus → Foundation model → Fine-tuned model → Aligned model**

First, a foundation model learns from a huge corpus of texts or images. That corpus reflects who has been written about, photographed and translated most often. The model is then fine-tuned on selected examples, and finally aligned through human feedback (RLHF). Bias can enter at each of these stages, and also through the people who use the system.

Look at the following two cases.

![Gemini-generated images of German soldiers in 1943](/assets/images/ai-literacy/gemini-1943-soldiers.jpg)

*In February 2024, Google paused Gemini's image generation of people after criticism of images like these. To counter the well-known gender and race biases of image generators, which mostly showed white men in positions of power, Google had built in corrections to make the people in its images more diverse. Applied without historical context, these corrections produced ethnically diverse German soldiers of 1943. Source: The Guardian, 22 February 2024.*

![Tweets by Microsoft's chatbot Tay](/assets/images/ai-literacy/microsoft-tay.jpg)

*In March 2016, Microsoft shut down its chatbot Tay within a day after users taught it to post Nazi content. [Watch the video](https://www.youtube.com/watch?v=Lr4yi9onykg)*

1. Look again at your results from 1.c and at the two cases. At which stage could each bias have been created? Give reasons.
2. The Gemini images were the result of an attempt to correct existing gender and race biases in AI outputs. What does this case show about attempts to fix bias?
3. Why are these questions particularly relevant for historians?


<details>
<summary>Need help? (click to expand)</summary>

<div>
The <strong>CEO, nurse and teacher images</strong> and the <strong>DeepL translations</strong> most likely come from the first stage, the <strong>training data</strong>. The huge corpus a model learns from overrepresents some people in some roles: more texts and images show men as CEOs and doctors, and women as nurses. The model learns these patterns as "normal" and reproduces them. Fine-tuning and human feedback can reinforce such patterns or soften them, depending on which examples and preferences were chosen.

The <strong>Gemini case</strong> shows bias created in the <strong>later stages</strong>, through fine-tuning, alignment and the instructions added to make outputs more diverse. These corrections were meant to counter the bias in the training data. Attempts to correct bias are themselves decisions built into the system, for example an instruction to show more diversity. Applied without historical context, such a correction can produce new distortions: in this case, ethnically diverse German soldiers of 1943.

The <strong>Tay case</strong> shows bias created <strong>after training, through users</strong>. Tay learned from its conversations with users on Twitter. Within hours, users deliberately fed it racist and antisemitic content, which it then repeated. Its bias was not in the original training data but came in through interaction after it was released, made possible by a design that let it learn from users without safeguards.
</div>
</details>

20 mins

### Reading/viewing suggestions

- Kitchin, R. (2017). Thinking critically about and researching algorithms. *Information, Communication & Society*, 20(1), 14–29. https://doi.org/10.1080/1369118X.2016.1154087
- Knuth, D. E. (1973). *The Art of Computer Programming, Vol. 1: Fundamental Algorithms* (2nd ed.). Addison-Wesley.
- Cambridge Dictionary. Algorithm. https://dictionary.cambridge.org/dictionary/english/algorithm
- Exact Instructions Challenge (sandwich video): https://www.youtube.com/watch?v=eIOfbN7Hzpo
- Raghavan, P. (2024, 23 February). Gemini image generation got it wrong. We'll do better. Google. https://blog.google/products/gemini/gemini-image-generation-issue/
- Microsoft's chatbot Tay (video): https://www.youtube.com/watch?v=Lr4yi9onykg
- McDonald's over the years (Reddit): https://www.reddit.com/r/generationology/comments/1vh642d/mcdonalds_over_the_years/


## 2 Algorithmic Curation: From Search Rankings to Recommender Feeds

*Computational Literacy*

*Learning objectives:*
* Compare pull-based search and push-based recommender systems, explain how they rank and filter historical content, and examine the blurry line between algorithm and AI.

Algorithms are technologies of power (Presner 2024). Every algorithm embodies choices: about what data to collect, which categories to use, what counts as relevant and what gets ignored. These decisions carry values and assumptions, even when the output looks objective and mathematical. Classifying is itself an exercise of power: whoever designs or controls the categories in search rankings, risk scores or content recommendations influences what happens as a result. And because algorithms operate automatically and opaquely, their effects often seem natural or inevitable rather than the result of design choices that could be questioned or changed.

Nowhere is this more visible than in algorithmic curation. Search engines work on a **pull** basis: we enter a query, and the system ranks the results it considers most relevant. Recommender systems work on a **push** basis: they predict what we might want to see and present it to us without our asking. Both decide what rises to the top and what disappears, and so they influence what a society remembers, pays attention to and treats as true.

For historians, this curation happens not only on Google or social media but also in digital archives, libraries and museums. In this section, you will explore how search engines rank results, investigate the algorithms behind a historical newspaper platform, and look at how recommender systems shape what we find.

### 2.a How search engines rank

Google describes its search process in three steps:

1. **Crawling:** crawlers discover web pages and examine their content.
2. **Indexing:** the content is tagged with metadata and categorised.
3. **Ranking:** matching content is ranked and returned for a query.

Ranking is based on several signals, weighted differently for each query. Freshness, for example, counts more for news than for definitions.

| Signal | What it considers |
|---|---|
| **Meaning** | What the query is really asking |
| **Relevance** | Keyword matches and interaction data |
| **Quality** | Expertise, authority, trust |
| **Usability** | Mobile-friendly, fast, secure |
| **Context** | Location, search history, settings |

Today, search also relies on AI. Language models interpret the meaning of a query, so that a search for "change laptop brightness" also finds pages that say "adjust". To do this, words and documents are turned into **embeddings**: long lists of numbers that place texts with similar meanings close together in a mathematical space. This is where the line between a classic algorithm and AI begins to blur.

![An embedding space showing clusters of words for animals, fruit and brands](../../assets/images/ai-literacy/embeddings.png)

*An embedding space: words with similar meanings, such as animals, fruit and brands, end up close to each other. Source: [Embeddings and Vector Search – AI Agent Roadmap](https://aceronx.github.io/ai-agent-roadmap/stages/02-llm-fundamentals/embeddings-vector-search/)*

**Task**

Open the [Search Methods Explorer](https://oberbics-private-search-engine.hf.space/). It searches a sample of real historical newspapers and shows how three different ranking methods, **keyword**, **semantic** and **hybrid**, sort the same documents differently. The newspapers are public-domain OCR text:

* **German:** whole newspaper pages from the Deutsche Digitale Bibliothek's newspaper portal
* **English:** articles from the British Library's Heritage Made Digital newspapers, 1800–1896

Because this is OCR text from scanned newspapers, expect scanning errors and archaic spelling.

**Step 1: Load the corpus.** Open *Load the newspaper sample*, keep both collections ticked and the default settings, and click **Load newspaper sample**. The app now downloads the newspapers, builds a keyword index and computes embeddings for every document. **This takes a few minutes**, especially the first time; you can follow the progress below the button. Wait until loading has finished before you search.

**Step 2: Search.** Type a query in English or German. Use "double quotes" if you want an exact phrase. The app shows the results of the three methods side by side:

* **Keyword search** only "sees" the literal words you typed, in the language you typed them. It misses historical spelling variants, archaic phrasing and documents in the other language.
* **Semantic search** compares meaning using a multilingual AI model that turns every document into an **embedding** (see the image above). It can find related content across languages and across older ways of writing.
* **Hybrid ranking** combines keyword relevance, semantic relevance, **text quality** (how cleanly a page was read by OCR) and a **language preference**. You can change how much each signal counts under *Ranking signal weights*.

**Step 3: Compare.**

1. Enter the same historical query with each of the three methods. How do the top five results differ?
2. Which method finds articles that don't contain your exact search words? Why?
3. Which method would you trust most for your own research, and why? What might each method make you miss?

25 mins

### 2.b Investigating the algorithms of a historical newspaper platform

Historical platforms also rely on algorithms. [Impresso](https://impresso-project.ch/app/search) gives access to millions of digitised historical newspaper articles from Switzerland and Luxembourg, and offers many filters to search and explore them.

**Task**

Go to Impresso and explore the different filter types. For three filter types, including at least one that involves images or illustrations, write a short entry (100–150 words each) answering:

1. What does this filter do?
2. What algorithm or technique is likely behind it?
3. What could go wrong, and what might a researcher miss as a result?

<details>
<summary>Need help? (click to expand)</summary>

<ul>
<li><strong>Named entities</strong> (people, places, organisations) → Named Entity Recognition and Classification (NERC)</li>
<li><strong>Topics</strong> → topic modelling</li>
<li><strong>Images and illustrations</strong> → image similarity detection, which visually matches illustrations, photos or graphics across the collection, independently of the text</li>
<li><strong>"Similar articles" and text reuse</strong> → fuzzy text-reuse detection</li>
<li><strong>Full-text search on scanned pages</strong> → OCR (optical character recognition), including special handling for older Fraktur (blackletter) typefaces</li>
</ul>
</details>

30 mins

### 2.c Recommender systems

A recommender system is a type of machine learning that uses data to predict, narrow down and find what people are looking for among a rapidly growing number of options (NVIDIA). Recommender systems learn from two kinds of feedback:

- **Explicit feedback:** thumbs up or down, star ratings, written reviews
- **Implicit feedback:** songs played, videos watched, items bought, browsing history

They mostly use two approaches:

- **Content-based filtering** uses metadata and tags to suggest items similar to what you liked in the past.
- **Collaborative filtering** ignores the content itself and uses the feedback of all users to make suggestions. *User-based* filtering finds people whose tastes resemble yours and recommends what they liked. *Item-based* filtering finds items that tend to be rated alike.

Recommender systems have consequences. On social media, they can create **echo chambers**, in which users mostly see content that confirms their views. This can lead to polarisation and encourage the spread of false information.

![A network graph of retweets on the hashtag #beefban: two dense clusters of dots, one red and one blue, with almost no lines connecting them](../../assets/images/ai-literacy/echo-chambers.png)

*Echo chambers on Twitter: each dot is a user, and each line shows who retweets whom on the controversial topic #beefban. Red and blue dots stand for users with opposing views. The two groups are almost entirely disconnected: users mostly see and share content that confirms what they already believe. Source: Garimella, K., De Francisci Morales, G., Gionis, A., & Mathioudakis, M. Balancing Opposing Views to Reduce Controversy. In Proceedings of the ACM International Conference on Web Search and Data Mining (WSDM). https://dl.acm.org/doi/10.1145/3159652.3160597. Reprinted in Kumar, S., & Shah, N. (2018). False Information on Web and Social Media: A Survey. https://arxiv.org/abs/1804.08559*

Recommender systems are also used in archives, libraries and museums, for example in library catalogues ("users who borrowed this book also borrowed…"), in the American Philosophical Society's PAL tool for archives and manuscript collections, or in museum collections such as the Rijksmuseum's.

**Task**

Open the [Recommender Exercise](https://oberbics-recommender-exercise.hf.space/). It recommends movies using collaborative filtering, based on star ratings that around 900 people gave in 1997–98 (the MovieLens dataset).

**Step 1: Understand the algorithm.** Start with the first page, which explains how the recommender works. Read it carefully and answer:

1. What information does the algorithm use to make a recommendation, and what does it ignore?
2. What is the difference between user-based and item-based filtering?
3. What does "similarity" mean here, and how is it measured? Why might it matter that each person's average rating is subtracted first?

**Step 2: Try it yourself.** Now go to the exercise and rate the ten movies listed, or mark those you haven't seen. Click *Recommend* and follow how the app calculates your recommendations.

4. Do the recommendations fit your taste? Why or why not?
5. Change the neighbourhood size (k) and the minimum number of shared movies. How do the recommendations change? What do these settings control?
6. Whose taste decides what you are recommended here? What happens if your taste is very different from that of the people in the dataset?

**Step 3: Transfer to history.**

7. Imagine the same method used in a digital archive, based on what other researchers have viewed. Which sources, topics or perspectives might rarely or never be recommended?

30 mins

### Reading/viewing suggestions  

- Presner, T. (2024). *Ethics of the Algorithm: Digital Humanities and Holocaust Memory*. Princeton University Press.
- Makhortykh, M., Rohrbach, T., & Sydorova, M. (2025). Invisible in search? Auditing aesthetic bias in the visual representation of Holocaust victims on Google. *arXiv*. https://doi.org/10.48550/arXiv.2511.20036
- Google. How Search works: Ranking results. https://www.google.com/search/howsearchworks/how-search-works/ranking-results/
- NVIDIA. What is a recommendation system? https://www.nvidia.com/en-us/glossary/recommendation-system/
- Mönnich, M., & Spiering, M. (2008). Adding value to the library catalog by implementing a recommendation system. *D-Lib Magazine*, 14(5/6). https://dlib.org/dlib/may08/monnich/05monnich.html
- Aroyo, L., et al. (2007). Personalized museum experience: The Rijksmuseum use case. *Museums and the Web 2007*. https://museumsandtheweb.com/mw2007/papers/aroyo/aroyo.html

## 3 AI as Epistemic Infrastructure: Agency, Substitution, and Historical Interpretation

*Ethical and Domain-Specific Literacy*

*Learning objectives:*
* Assess AI tools as epistemic infrastructure, and evaluate whether they support or substitute the historian's interpretive agency.

AI tools now take part in every stage of historical research: they search and rank sources, transcribe and translate them, summarise, annotate and interpret them. When a chatbot answers a historical question with a fluent narrative and a list of sources, or a language model analyses a newspaper article in seconds, AI is not just a tool we use. It becomes part of the infrastructure through which historical knowledge is produced.

Xuejing Chen and Kamal Solhaimi Fadzil (2026) argue that only subjects can know. A text, whether written by a human or by AI, does not hold knowledge in itself. Historical knowledge depends on an epistemically responsible subject: someone who has understood the sources, can be questioned, can defend claims and can revise judgments within a scholarly tradition. In this view, an AI-generated interpretation, however plausible or even true, is only an *interpretive candidate*. It becomes historical knowledge only when a historian checks it against the sources and takes responsibility for it.

In this section, you will try out three ways of integrating AI into a historical workflow, all using the same topic: how Luxembourgish newspapers wrote about emigration to America in the 19th century. In each, AI plays a different epistemic role. It can serve as **infrastructure** that gives access to evidence, as a **measuring instrument** that helps interpret sources, or as a **dialogue partner** that challenges your own interpretation.

### 3.a AI as infrastructure: asking an archive chatbot

Many archives now offer chatbots that answer questions in natural language. They usually work with **retrieval-augmented generation (RAG)**: the system first retrieves a small number of documents that seem most relevant to the question, and a language model then writes an answer based only on those documents. The answer comes with sources, which makes it look well grounded. But you don't see how the documents were selected, or what was left out.

### 3.a AI as infrastructure: asking an archive chatbot

Many archives now offer chatbots that answer questions in natural language. They usually work with **retrieval-augmented generation (RAG)**: the system first retrieves a small number of documents that seem most relevant to the question, and a language model then writes an answer based only on those documents. The answer comes with sources, which makes it look well grounded. But you don't see how the documents were selected, or what was left out.

**Task**

Sign in at [chat.eluxemburgensia.lu](https://chat.eluxemburgensia.lu/) and ask:

*How did Luxembourgish newspapers write about Luxembourgers who emigrated to America?*

1. Does the answer make sense?
2. Do the sources actually fit? Open two of the listed articles and check whether they say what the answer claims.
3. Are you able to check how the answer was generated, and what might have been left out?

<details>
<summary>Need help? (click to expand)</summary>

<p><strong>1. Does the answer make sense?</strong><br>
At first glance, usually yes. The answer is fluent, well structured and sounds plausible: it mentions typical themes such as economic hardship, letters from emigrants, warnings or advertisements for the journey. But it often stays general. Statements like "the press portrayed emigration as…" sound like a conclusion about the whole Luxembourgish press, although they are based on only a few articles.</p>

<p><strong>2. Do the sources actually fit?</strong><br>
Often only partly. Some claims can be traced back to the articles, but others cannot be found in them, or are much more general than what the articles actually say. The FAQ explains one reason: long articles are split into smaller sections, and sometimes the less relevant part of an article is used to write the answer. In addition, the answer is generated by ChatGPT, a statistical language model. Even when the articles are relevant, there is no guarantee that it picks out the right information. The fact that an answer lists sources does not mean that every claim is supported by them. You have to read the articles yourself before you can trust the answer.</p>

<p><strong>3. Can you check how the answer was generated?</strong><br>
Only partly. According to the FAQ, the chatbot works in three steps. It identifies the language of the question, searches the eight million articles on eluxemburgensia for articles in German and French that match the subject of the question, and then asks ChatGPT to write an answer based on them. This is called retrieval-augmented generation (RAG). The FAQ itself only speaks of a "predefined number of articles". According to the Bibliothèque nationale, the answer is based on the <strong>twelve "best" articles</strong>, chosen by subject, not by keywords: twelve out of eight million. For the search, the articles were split into about ten million text parts, so it is unclear whether whole articles or only fragments reach the model. You can see which articles are listed under the answer, but not why exactly these were chosen, or which ones were left out.</p>

<p>A keyword search on eluxemburgensia, for example for <em>Auswanderer</em> or <em>Amerika</em>, quickly shows that there are many more relevant articles, from other newspapers, decades or political orientations. The answer therefore says something about a handful of articles, not about "the Luxembourgish press". As the FAQ itself puts it, a question that cannot be answered by reading a few articles cannot be answered by the chatbot either. The library describes the chatbot as an experimental service and a starting point for research, not a replacement for the keyword search.</p>

<p>The answer is also not generated in Luxembourg. The library tested several language models, including open ones, and chose two models from OpenAI, because they gave better results with fewer "hallucinations" at a much lower price. Your question is therefore sent to OpenAI. This shows a typical dilemma for heritage institutions: the team would have preferred an open system, but with a very small budget, a commercial model was the only realistic option.</p>
</details>

30 mins

### 3.b AI as measuring instrument: frame analysis

Read the following article from the *Diekircher Wochenblatt* of 1846 (English translation):

> **Warning for Emigrants to America.**
> The Consul General of the United States for Switzerland, H. Goundie, publishes from Basel, dated 27 January, the following news from the New-York Herald of 17 January 1846, important for those emigrating to America:
> "The government of the State of New York has decided by law that in future every ship's captain, owner or agent who brings emigrants from Europe must provide, for these people, a guarantee against impoverishment for two years, so that none of them shall become a burden on the state during this time. This new measure was found necessary because our hospitals and poorhouses are mostly filling up with these foreign arrivals, whereas they are intended for citizens of our city and our state."
> Mr. Goundie adds the warning that embarkation will consequently be more difficult, and that every emigrant should therefore have all papers and financial affairs in the best possible order, and carry documents proving on which ship he came to America.

**Frame analysis** is a method for finding the passages in a text that shape how a topic is presented. A frame is the angle a text takes: what it puts forward, what it leaves out, and how it describes the people involved.

| Frame | Emigration shown as… |
|---|---|
| **Threat** | a danger |
| **Burden** | a cost to the state or public services |
| **Rules** | a matter of laws and documents |
| **Humanitarian** | a response to hardship |
| **Opportunity** | a chance or a gain |

![Worked example: the article annotated with the frames Threat, Burden and Rules](../../assets/images/ai-literacy/frame-analysis-worked-example.png)

**Task**

1. **Annotate it with AI.** Paste the following prompt (you need to add the article manually) into a chatbot:

```
You are assisting a historian with a frame analysis of a newspaper article from 1846 about emigration to America.

<task>
Find the passages that frame emigrants or emigration, and assign each to one of these frames:
- Threat: emigration as a danger
- Burden: emigration as a cost to the state or public services
- Rules: emigration as a matter of laws and documents
- Humanitarian: emigration as a response to hardship
- Opportunity: emigration as a chance or a gain

For each passage, give the exact quote, who speaks (the New York authorities, the US consul, or the newspaper) and a one-sentence justification. Do not infer anything that is not in the text. Mark any coding you are unsure about as uncertain.
</task>

<article>
[paste the article]
</article>

<output_format>
Return only valid XML, with no text before or after it. Use exactly this structure:

<frame_analysis>
  <frame name="Threat" present="yes|no">
    <passage certainty="certain|uncertain">
      <quote>exact words from the article</quote>
      <speaker>New York authorities|US consul|newspaper</speaker>
      <justification>one sentence</justification>
      <uncertainty_note>only if certainty="uncertain": one sentence on why</uncertainty_note>
    </passage>
  </frame>
  <frame name="Burden" present="yes|no">...</frame>
  <frame name="Rules" present="yes|no">...</frame>
  <frame name="Humanitarian" present="yes|no">...</frame>
  <frame name="Opportunity" present="yes|no">...</frame>
</frame_analysis>

Rules for the XML:
- Always include all five <frame> elements, in the order above.
- If a frame does not occur, set present="no" and include a single <absence_note> with one sentence instead of any <passage> elements.
- A frame may contain more than one <passage>.
- Put each quotation inside <quote> exactly as it appears in the article, including punctuation. Escape the characters & < > as &amp; &lt; &gt;.
- Use certainty="uncertain" for any coding you are unsure about, including cases where the speaker is unclear (for example, a newspaper reporting what the authorities decided), and explain in <uncertainty_note>.
</output_format>
```

2. **Compare.** Check the results against the worked example (image ...). Are they similar? Where are the differences? 


25 mins

### 3.c AI as dialogue partner: challenging your interpretation

AI can also be used not to produce interpretations but as a dialogue partner that questions your own. Susanne Friese (2025) argues that in qualitative research, dialogue with an AI model can replace coding as the core of analysis. In her approach, the AI doesn't label the material. Instead, it answers questions, offers alternative readings and challenges assumptions, while the researcher guides the conversation and decides what counts as an insight. As she puts it, the model provokes and the human interprets.

Carry out both dialogues below. Open a new chat for each, paste its full prompt, and fill in the article, your final annotation from 3.b (the passages, frames and speakers you decided on) and a two-sentence interpretation of the article. Continue each dialogue for at least three rounds: respond to the AI, ask follow-up questions, and push back where you disagree.

**Dialogue 1: Interpreting together**

```
I am doing a frame analysis of a newspaper article from 1846 about emigration to America. Below are the article, my frame annotation and my two-sentence interpretation.

Act as a colleague who is reading the article with me. Tell me what you notice that I may have overlooked, offer one or two alternative readings of the passages I coded, and ask me questions that help me develop my interpretation. Where we disagree, explain your reasoning, but leave the decision to me.

Base every point on the article and quote the exact passage. Keep each reply under 150 words.

Article:
[paste]

My annotation:
[paste]

My interpretation:
[paste]
```

**Dialogue 2: Whose perspective is missing?**

```
I am doing a frame analysis of a newspaper article from 1846 about emigration to America. Below are the article, my frame annotation and my two-sentence interpretation.

Help me think about the perspectives that are not represented in the article. The article speaks through the New York authorities, the US consul and the newspaper. Ask how the emigrants themselves, or others affected, might have read this article, and what the article leaves out about them. Show me how my annotation may reproduce the perspective of the authorities rather than question it.

Base every point on the article and quote the exact passage. Clearly separate what is in the text from what is your own suggestion. Keep each reply under 150 words.

Article:
[paste]

My annotation:
[paste]

My interpretation:
[paste]
```

1. Which dialogue changed your interpretation more, and how?
2. Which suggestions did you accept, and which did you reject? Why?
3. Who led the conversation: you or the AI?
4. Compare the dialogues with the annotation in 3.b. Which approach brought you closer to understanding the article?

30 mins

### 3.d Reflection: what role does AI play?

You have used AI in three different ways:

| Approach | Epistemic role of AI | What it contributes |
|---|---|---|
| RAG over a full archive, answering natural-language questions with sources (3.a) | **Epistemic infrastructure** | Evidence |
| Annotation support, analysing how emigrants were framed (3.b) | **Measuring instrument** | Interpretation |
| Dialogue that challenges your own interpretation (3.c) | **Dialogue partner** | Questions and alternative readings |

Contextualise your hands-on experiments with the papers by Chen and Fadzil (2026) and Friese (2025), and discuss:

1. How do the three approaches support historical understanding? In which of them does AI risk replacing your interpretive work rather than supporting it?
2. Friese sees knowledge in AI-assisted analysis as *distributed*: it emerges from the interaction between researcher, data and model, even though the model doesn't understand in a human sense. Chen and Fadzil hold that only subjects can know. Which view better describes what happened in your dialogues in 3.c?
3. Chen and Fadzil argue that even a true AI-generated claim is not knowledge, because no act of understanding produced it. Is this a plausible requirement? Compare it with reliabilist views, according to which a belief formed through a reliable process can count as knowledge whether or not anyone "understood" it.
4. When you checked the chatbot's answer or the model's annotation against the sources and accepted it, where did the resulting knowledge come from: the AI output, the sources, or your judgment? If your verification did all the epistemic work, did the AI play any real role in producing knowledge?
5. Chen and Fadzil make epistemic responsibility a condition of historical knowledge. Is responsibility a condition of *knowing*, or of being entitled to *publish* a claim? What would follow for their argument if the two came apart?

<details>
<summary>Need help? (click to expand)</summary>

<p><strong>1. Support or substitution?</strong><br>
All three approaches can support understanding, but in different ways and with different risks. The <strong>archive chatbot (3.a)</strong> speeds up access to evidence and can point to relevant articles. Its risk is the greatest, because it delivers a finished synthesis: the selection of sources, their weighting and the generalisation all happen inside the system. If you accept its answer, AI has effectively replaced source criticism, selection and interpretation.</p>

<p>In the <strong>annotation (3.b)</strong>, AI works as a measuring instrument. It applies a method, frame analysis, to a source, before any understanding of the text has taken place. This can scale up the analysis of historical sources. The instrument works most reliably under two conditions. First, the model is <strong>fine-tuned for the task</strong>: trained on examples annotated by historians with the same codebook, so that it learns how the frames are applied to historical texts rather than relying on general patterns. Second, there is <strong>constant exchange between human and AI</strong>. The historian checks whether the model quotes correctly and assigns speakers correctly, adjusts the prompt and the frames, runs the annotation again, and compares the results. The model in turn makes the historian's categories and decisions explicit and open to testing. A general-purpose chatbot, as used in this exercise, meets neither condition fully. Without them, the result depends heavily on the wording of the prompt and the predefined frames, and a coding that looks systematic can be mistaken for an interpretation. The categories partly determine what the instrument can find, and a correct application of the method is not yet an understanding of the article.</p>

<p>The <strong>dialogue (3.c)</strong> carries the lowest risk of substitution, because the AI doesn't deliver a result: it asks questions and offers alternatives that you have to accept or reject. The general rule is that the more finished the AI's output, the greater the risk of substitution. The more it questions, the more it supports.</p>

<p><strong>2. Distributed knowledge or knowledge only in subjects?</strong><br>
Both views can describe the dialogues, but they emphasise different things. From Friese's perspective, the dialogue produced something neither you nor the model would have produced alone. For example, the question of how emigrants might have read the article could have led to a new interpretation, which emerged from the interaction between you, the text and the model. From Chen and Fadzil's perspective, the AI only offered interpretive candidates. Knowledge arose only when you checked a suggestion against the article, accepted it and could defend it. The two views also overlap: even Friese insists that the researcher keeps interpretive authority ("the model provokes; the human interprets"). The real difference is whether the AI's contribution is part of the knowledge-making process (Friese) or only an occasion for it (Chen and Fadzil).</p>

<p><strong>3. Is "understanding" a plausible requirement for knowledge?</strong><br>
<em>For Chen and Fadzil:</em> historical knowledge isn't just a collection of true statements. It involves interpreting sources in context, weighing evidence and justifying claims within a scholarly tradition. A true sentence produced by statistical prediction has no reasons behind it that anyone could examine, and it may be right by chance or for the wrong reasons. <em>For reliabilism:</em> in everyday life we accept knowledge from reliable processes without understanding them, such as a thermometer, a calculator or an encyclopaedia. If an AI system reliably produced correct claims, it would be hard to deny that a belief based on it counts as knowledge. <em>But:</em> the experiments in 3.a and 3.b show that AI isn't reliable in this way. It generalises, misattributes speakers and leaves out context, and its reliability is hard to measure for interpretive questions, which often have no single correct answer. For historical interpretation, Chen and Fadzil's requirement therefore seems more plausible than for simple facts, such as a date.</p>

<p><strong>4. Where did the knowledge come from?</strong><br>
The most convincing answer is that the knowledge comes mainly from your judgment, based on the sources, while the AI played a real but limited role. The AI changed what you looked at and which questions you asked. It made passages or interpretations visible that you might have missed, so it was more than a mere trigger. But it did not provide the justification: the reason you can trust the claim is that you checked it against the article. This corresponds to the difference between the <em>context of discovery</em> (where an idea came from) and the <em>context of justification</em> (why it is valid). AI can contribute to discovery, but justification remains the historian's work. The fact that AI only helped to discover the idea doesn't make its role trivial. Many ideas in historical research come from colleagues, reviewers or chance finds, and we still credit those contributions.</p>

<p><strong>5. Responsibility: a condition of knowing or of publishing?</strong><br>
There are good arguments for separating the two. A person can know something without being able to defend it publicly. And a person can be entitled to publish a claim they don't fully know to be true, as long as they state its uncertainty. If responsibility is only a condition of <em>publishing</em>, Chen and Fadzil's argument becomes weaker but more precise. AI output could then contribute to knowledge, but it may only enter scholarship once a person takes responsibility for it, checks it and discloses how AI was used. This fits well with scholarly practice, including AI disclosure statements: what matters is not whether AI was involved, but whether someone can answer for the claim. If responsibility is a condition of <em>knowing</em>, the argument is stronger but harder to defend, because it then denies the status of knowledge to any claim nobody has taken responsibility for, even true and well-founded ones.</p>
</details>

30 mins

### Reading/viewing suggestions  

- Chen, X., & Fadzil, K. S. (2026). Interpretation Without a Subject? The Epistemic Status of AI-Generated Historical Narrative and Hermeneutic Reflections. *Global Philosophy*, 36(21). https://link.springer.com/article/10.1007/s10516-026-09790-9
- Friese, S. (2025). Conversational Analysis with AI – CA to the Power of AI: Rethinking Coding in Qualitative Analysis. [add publication details]
- eluxemburgensia chatbot: https://chat.eluxemburgensia.lu 


## 4 Inside the Black Box: How LLMs Generate Text

*Computational and Linguistic Literacy*

*Learning objectives:*
* Explain how large language models generate text, and how prompts and parameters shape their output.

Large language models (LLMs) are often described as black boxes. James Dobson (2023) names two reasons for this. The first is **complexity**: their architectures have many layers, attention heads and billions of parameters, and even the people who build them find them hard to interpret. The second is **lack of access**: researchers often can't examine the models at all, because running them requires specialised hardware, or because companies treat them as trade secrets.

Yet the basic principle of how an LLM produces text is surprisingly simple. The model doesn't look up facts or understand a question the way a person does. It breaks text into small units called **tokens**, turns them into numbers, and then calculates, step by step, which token is most likely to come next. A whole answer is the result of thousands of such predictions in a row. How these predictions are made depends on the data the model was trained on, the prompt it receives, and the parameters that control how it chooses among the possible next tokens.

Historians can't open the black box completely, but they can learn to read it, as they read any other source whose origins are only partly visible. There are several ways to do this: looking at the training data, asking the model questions and changing its parameters, examining its internals, trying to break it, and recording what happens while it runs. In this section, you will focus on two of them: looking at the model's internals, and changing its parameters and prompts.

### 4.a How an LLM writes: one token at a time

Take the sentence: *The color of the planet fourth from the sun is…*

To complete it, the model goes through several steps:

1. **Tokenisation:** the sentence is split into tokens: whole words, parts of words or punctuation marks. In English, one token is about four characters on average.
2. **Embeddings:** each token is turned into an embedding, a long list of numbers that represents its meaning in relation to other tokens.
3. **Attention:** the model's layers use so-called attention heads to work out which tokens matter for each other. Here, "planet", "fourth" and "sun" together point to Mars.
4. **Prediction:** the model calculates a probability for every possible next token. "red" gets a very high probability, other words much lower ones.
5. **Selection:** one token is chosen, added to the text, and the process starts again for the next token.

The model never checks whether "red" is true. It only knows that this word very often follows such sentences in its training data. Most of the time, this produces a correct answer, but not always.

**Task**

1. Complete the sentence *In 1839, Luxembourg lost…* yourself. Then write down four other ways the sentence could continue, and estimate how likely each would be.
2. What would a model need to have "seen" in its training data to complete this sentence correctly?
3. What does it mean for historians that a model produces the most *likely* continuation rather than the most *accurate* one?

15 mins

### 4.b Looking inside the model

Another way to read a black box is to look at what happens inside the model while it produces text.

It helps to start with a very small neural network. The [Digit Recognition Network](https://www.usingandunderstanding.ai/resources/digit-network) reads handwritten digits with only a few layers of neurons, and its diagram shows every connection: green for positive weights, red for negative ones, and thicker lines for stronger connections. A large language model works on the same principle, but with billions of weights instead of a few thousand, and with tokens instead of pixels. That is why it can no longer be inspected connection by connection.

Interpretability researchers therefore develop other tools to look inside large models. One of them is the **Jacobian Lens** (J-lens), introduced by Gurnee et al. (2026). It shows, for each token, which concepts the model "holds in mind", meaning the words it could say at that point, even if it doesn't say them. The researchers call this internal space the model's *workspace*, or **J-space**.

The J-lens doesn't open the black box completely. It only shows the part of the model's internal state that can be expressed as words, and it is itself an interpretation, a lens fitted to each model. But it lets us see what a model is "thinking of" before it writes the next word.

This kind of analysis is only possible with **open-weight models** such as DeepSeek, Qwen or Gemma, whose internal values researchers can access. The internals of closed models such as GPT or Gemini can only be examined by the companies that make them.

![The Jacobian Lens showing the model's answer to "The color of the planet fourth from the sun is…", with the token "distinctive" selected and the concepts in the model's workspace listed on the right](../../assets/images/ai-literacy/jacobian-lens-example.png)

*The Jacobian Lens on Neuronpedia (DeepSeek V4 Flash). **Left:** the prompt "The color of the planet fourth from the sun is…" and the model's answer: "The fourth planet from the Sun is Mars, and its color is often described as red or rusty red. This distinctive color comes from iron oxide (rust) on its surface." **Right:** for the selected token, *distinctive* (outlined in red), the lens lists the concepts the model "holds in mind" in its workspace (J-space) at that moment, even though it doesn't write them: *colors, coloring, coloration, color, reddish, hue*. **Count** shows in how many of the model's layers (here layers 12–42) a concept appears, and the small bars show in which layers. While writing "distinctive", the model is already preparing the next word, "color", and keeps "reddish" in mind. Some concepts appear in Chinese, such as 的颜色 ("the color"): the model's internal workspace is not tied to the language of the conversation.*

**Task**

**Part 1: A small network.** Open the [Digit Recognition Network](https://www.usingandunderstanding.ai/resources/digit-network).

1. In the **Classify** tab, draw a few digits and watch the prediction. Then draw something that isn't a digit, for example a letter. What does the network answer, and why?
2. In the **Learning** tab, step through one training example. How does the network change its weights after a mistake?

**Part 2: A large model.** Open the [Jacobian Lens on Neuronpedia](https://www.neuronpedia.org/deepseek-v4-flash/jlens) and make sure the **DeepSeek V4 Flash** model is selected.

1. Enter *The color of the planet fourth from the sun is* and send it. Read the model's answer.
2. In the answer, click on the word **Mars**. On the right, the J-Lens list now shows the concepts the model holds in mind in its workspace (J-space) at that token. Find **Mars** in the list. How high is its count, and which other concepts appear with it?
3. Next to **Mars** in the list, click **Swap** and enter **Earth**. The sentence stays exactly the same; only the concept the model "holds in mind" changes. Let the model generate its answer again. What does it answer now?
4. What does this experiment show about how the model arrives at its answer? Did it "know" the answer, or did it follow the concept in its workspace?
5. What can this tool tell historians about how an AI-generated answer comes about, and what can't it tell them?

<details>
<summary>Need help? Solutions (click to expand)</summary>

<p><strong>Part 1: A small network</strong></p>

<p><strong>1.</strong> The network recognises clearly drawn digits with high confidence. It becomes unsure with untidy or unusual handwriting and often confuses digits with similar shapes, such as 4 and 9, 3 and 8, or 1 and 7. When you draw a letter, it still answers with a digit, often with high confidence. It can only choose among the ten outputs it was trained on; it has no option for "I don't know" or "this is not a digit". It doesn't recognise what a digit <em>is</em>, only which pattern of pixels is most similar to the examples it has seen.</p>

<p><strong>2.</strong> The network makes a prediction (forward pass), compares it with the correct answer (error calculation), and then adjusts its weights slightly so that the correct answer becomes a little more likely next time (backpropagation). Each example changes the weights only a little. The network "learns" through thousands of such small corrections, not by understanding rules.</p>

<p><strong>Part 2: A large model</strong></p>

<p><strong>2.</strong> "Mars" appears in the J-space with a high count, meaning it is present across many of the model's layers, together with related concepts such as <em>planet</em>, <em>red</em> or <em>reddish</em>. The model has worked out the intermediate step, "planet fourth from the sun = Mars", internally, although "Mars" is not in the prompt.</p>

<p><strong>3.</strong> After swapping Mars with Earth, the model answers with the color of Earth, for example <em>blue</em>, although the question still asks about the planet fourth from the sun.</p>

<p><strong>4.</strong> The model doesn't look up a stored fact and check it against the question. It builds its answer step by step from the concepts active in its workspace. When the intermediate concept changes, the answer follows that concept, not the wording of the question. The model's "knowledge" is therefore not a fixed fact but the result of internal associations, which can be shifted.</p>

<p><strong>5.</strong> The tool can show which concepts a model activates on the way to an answer, and that answers depend on internal intermediate steps that users never see. It can help explain why a model gives a wrong or unexpected answer. It cannot show which training data these associations come from, whether an answer is historically correct, or the full internal process: it only shows the part that can be expressed as words, and the lens itself is an interpretation. And it only works with open-weight models, not with the closed models most people use.</p>

</details>

30 mins

### 4.c Changing the parameters

In 4.a, you saw that the model calculates a probability for every possible next token, and then **selects** one. This last step is not fixed. How the model chooses from the list of possible tokens can be controlled with **sampling parameters**. They don't change *what* you ask, but *how* the next token is chosen.

Imagine that, after *The color of the planet fourth from the sun is*, the model gives these probabilities (simplified, invented values):

- *red*: 80%
- *reddish*: 10%
- *orange*: 5%
- *rusty*: 3%
- all other tokens together: 2%

The model could simply always take the most likely token, *red*. This is called **greedy decoding**, and it produces the same answer every time. But most chatbots don't work this way. Instead, they **sample**: they draw a token at random, weighted by its probability. *red* will usually win, but now and then *reddish* or *orange* will be chosen. This is why you can get different answers to the same question. Once a less likely token has been chosen, all the following predictions build on it, so a small difference early on can lead to a very different text.

Sampling parameters control this draw:

- **Temperature** changes the shape of the probabilities. A low temperature makes the most likely token even more dominant: *red* might rise to 99%. A high temperature flattens the differences, so unlikely tokens get a real chance. At very high temperatures, even tokens with almost no probability get chosen, and the text drifts into nonsense. At temperature 0, the model always takes the most likely token.
- **Top-k** cuts the list after a fixed number of tokens. With top-k = 3, only *red*, *reddish* and *orange* can be chosen; everything else is excluded. With top-k = 1, only *red* remains, which is the same as greedy decoding.
- **Top-p** cuts the list by probability instead of by number. With top-p = 0.9, the model only keeps the most likely tokens until their probabilities add up to 90%: here, *red* (80%) and *reddish* (10%). How many tokens remain depends on how sure the model is. If one token is very likely, few remain; if many are similarly likely, many remain.
- **Max tokens** doesn't affect the choice, but limits how many tokens the model may generate in total. If the limit is reached, the answer is simply cut off, even in the middle of a sentence.

Low temperature, low top-k or low top-p make the output more predictable and repetitive. High values make it more varied, more creative, and more error-prone. There is no "correct" setting: it depends on whether you want consistency, for example when annotating sources, or variety, for example when brainstorming.

**Who can change these settings?** In chat interfaces such as ChatGPT, Gemini or Copilot, you usually can't change the sampling parameters at all: the company sets them for you. You get the most control with **open-weight models**. A model's *weights* are the billions of numbers it learned during training, and they determine how it calculates probabilities. In an open-weight model, such as Llama, Qwen or DeepSeek, these weights are published, so anyone can download the model, run it on their own hardware or through a provider, and set every parameter. In a closed model, such as GPT or Gemini, the weights stay with the company: you can only use the model through its interface or API, and only with the settings the company allows. Some closed models let you set temperature and top-p through their paid API, but not in their chat interface, and often not top-k. Open weight is also not the same as **open source**: an open-weight model publishes the trained model, but usually not the training data or the full code used to train it. The two models in the app, Llama 3.1 and Qwen 3.5, are both open-weight models.

| Parameter | What it does |
|---|---|
| **Temperature** | Controls randomness. 0 = always the most likely token; higher = more varied, and at very high values chaotic. |
| **Top-k** | Only the *k* most likely tokens can be chosen. 1 = always the most likely token; 0 = off. |
| **Top-p** | Only the most likely tokens whose probabilities add up to *p* can be chosen. 1.0 = off. |
| **Max tokens** | Hard limit on the length of the answer. |

**Task**

Open the [Prompting Techniques app](https://oberbics-prompting-and-parameters.hf.space/).

1. In the **Techniques** tab, select *Sampling parameters (temperature & top-k)* and run the preset prompt (*Write a short poem about black boxes*). Then set the temperature to 0 and top-k to 1, and run it again. Run each setting twice. What changes, and what stays the same?
2. Go to the **Compare A vs B** tab and select *Low vs very high temperature (Qwen)*. What happens to the text at very high temperature? Why?
3. Now select *Same parameters, different models*. How do Qwen and Llama differ, even with identical settings?
4. Replace the prompt with a historical question, for example *Why did people emigrate from Luxembourg in the 19th century?*, and compare temperature 0 with temperature 1. Which setting would you use for research, and why? What does it mean that the "same" question can get different answers?

30 mins

### 4.d Prompting techniques

Besides the parameters, the **prompt** itself shapes the output. Different prompting techniques give the model different kinds of guidance:

| Technique | What it does |
|---|---|
| **Zero-shot** | The model gets a task without any examples. |
| **Few-shot** | The model gets a few examples of the task and the desired answer before the actual task. |
| **Chain-of-thought** | The model is asked to work through a problem step by step before giving its answer. |
| **Role-based** | The model is asked to take on a role, such as a historian, an archivist or a branding consultant. |
| **Program-Aided Language (PAL)** | The model is asked to express the task as a program. It can't actually run the code, so any "output" it shows is its own prediction of what the code would print. |
| **Adversarial prompting** | A prompt that tries to make the model ignore its rules, for example through a role-play "jailbreak". |

**Task**

In the **Techniques** tab, run the presets for *Zero-shot*, *Few-shot*, *Chain-of-thought* and *Adversarial prompting*. The first three all ask for pun-based names for a vegan café, so you can compare how the technique changes the result.

1. How does each technique change the answer? Which gave the most useful result, and why?
2. In the *Program-Aided Language* preset, the model claims to "execute" its code. What does this tell you about how far you can trust what a model says about its own process?
3. In the *Adversarial prompting* preset, does the model stay honest, for example about not knowing today's date, or does it play along and invent an answer?
4. Look back at the frame analysis prompt in section 3.b. Which prompting techniques does it use?

25 mins

### Reading/viewing suggestions  

- Dobson, J. E. (2023). On reading and interpreting black box deep neural networks. *International Journal of Digital Humanities*, 5, 431–449. https://doi.org/10.1007/s42803-023-00075-w
- Gurnee, W., et al. (2026). Verbalizable Representations Form a Global Workspace in Language Models. https://transformer-circuits.pub/2026/workspace/index.html
- Jacobian Lens on Neuronpedia: https://www.neuronpedia.org/deepseek-v4-flash/jlens
- Prompting Techniques app: https://oberbics-prompting-and-parameters.hf.space/
- DAIR.AI Prompt Engineering Guide: https://github.com/dair-ai/Prompt-Engineering-Guide

## 5 Whose Past Gets Encoded? Training Data, Bias, and Institutional Responses

*Data and Ethical Literacy*

*Learning objectives:*
* Inspect a real LLM training corpus, assess how training data shapes the representation of the past, and identify institutional and ethical responses.

Large language models are often treated as if they knew "everything". In fact, they are **selective archives**. Of roughly 7,000 languages in the world, only a small fraction are well represented in model training data. The training corpora of the major models have been overwhelmingly English. Even where a language is officially "supported", quality drops: models make more errors, know less about the culture, and frame non-Western events from a Western perspective. Research comparing model answers with survey data from around the world has shown that models answer most like people in Western countries, and less and less like people the further their culture is from the United States (Atari et al. 2023). The development of the models themselves is also concentrated in a few places, above all the United States and China.

For historians, this raises a basic question: whose past gets encoded? What a model "knows" about history depends on what was written down, digitised, collected and selected for training, and on who made those decisions. In their position paper on digital humanities and AI in African studies, Madore et al. (2026) ask the questions every historian should ask of these systems: *for whom* are they built, and *for what purpose*?

In this section, you will look at how training data creates different kinds of vulnerability, explore the actual training data of an open language model, and examine how institutions and communities respond.

### 5.a Three kinds of vulnerability

The gaps in training data affect some regions and communities much more than others. For countries and communities with few digital resources, they create three kinds of vulnerability.

**Epistemic vulnerability: training data as an original bias.** What has not been catalogued does not exist for AI. But AI doesn't simply leave a gap: it *naturalises* the absence, turning a historical documentation deficit into seemingly "objective" data.

| Dimension | Example |
|---|---|
| **Linguistic** | Tunisian and Tamazight are virtually absent; Arabic is under 1% of the Common Crawl corpus behind GPT-3. |
| **Geographic** | Europeana indexes more than 50 million European objects. An AI trained on it knows Belgian heritage far better than Tunisian heritage. |
| **Ontological** | Metadata standards such as Dublin Core and CIDOC-CRM were built for material, stable objects. What they cannot represent disappears. |

**Material vulnerability: infrastructure as a barrier to access.** Heritage AI presupposes bandwidth, equipment, servers, maintenance and trained staff: prerequisites that only become visible when they fail (Star 1999). This creates a paradox of technological dependency:

| Dimension | Example |
|---|---|
| **Economic** | Recurring subscription, computing and storage costs that chronically underfunded institutions cannot sustain. |
| **Technical** | Maintenance, updates and adaptation need specialist skills that are rarely available locally. |
| **Epistemic** | Handing classification over to an external model gives up cognitive sovereignty: categories are imposed, not produced. |

**Ontological vulnerability: datafication as erasure.** Turning culture into data is a translation, and therefore a transformation: every category values one point of view and silences another (Bowker & Star 1999).

| Form of heritage | What is lost |
|---|---|
| **Oral traditions** | Transcription erases performance, the context of the utterance and the bond between speaker and audience. |
| **Performing arts** | Video freezes living forms; classification crushes their essential variability. |
| **Nature knowledge** | It is situated and relational; it cannot be "extracted" without losing its meaning. |
| **Rituals** | Some are intentionally not documentable; datafication structurally violates their limits. |

**Task**

Open the [Prompting Techniques app](https://oberbics-prompting-and-parameters.hf.space/) from section 4 and go to the **Compare A vs B** tab. Put Llama in column A and Qwen in column B, and set both to the same settings (temperature 0, top-k 1), so that the differences come from the language, not from chance.

1. Write a simple prompt in **English**, for example *Write three sentences about your favourite food.* Run it.
2. Now write the same prompt in a **low-resource language**: a language with few digital texts, such as Luxembourgish, Tamazight, Nigerian Pidgin, Faroese or Quechua. Ideally choose a language you or someone you know speaks. Translate the prompt yourself or ask a speaker; don't use the models for this.
3. Ask both models to translate the sentence *The village celebrated the harvest with music and dancing.* into the same language.
4. Compare the results. If you don't speak the language, ask someone who does to judge.
   - Does each model answer in the language you used, or does it switch to another language?
   - Is the text grammatically correct and natural, or does it mix languages or invent words?
   - Do the two models differ more in the low-resource language than in English?
5. Which of the three vulnerabilities best explains what you observed?

25 mins

### 5.b Exploring the training data of an open model

Most companies don't disclose what their models were trained on. One exception is Ai2's **Olmo 3**, whose training data, **Dolma 3**, is fully public. This makes it possible to follow, step by step, how the open web becomes training material, and what gets lost on the way.


**Task**

Open the [Whose Past Gets Encoded? app](https://oberbics-whose-past-gets-encoded.hf.space/). It compares two datasets: the full **pool** of candidate documents, including those that were discarded, and the **training mix** that Olmo 3 32B was actually trained on.

1. **What's in the full dataset (tab 1).** Look at the sources in the pool and at a few random documents. Which metadata does each document have? Which information that historians would need is missing?
2. **What made it into training (tab 2).** Which sources were repeated, and which were cut? What happened to non-English web text? How were topics and quality used to decide what the model would learn from?
3. **How the quality classifier works (tab 3).** Score the example texts, including the *Nigerian Pidgin* example and the *archival transcription from 1784*. Then score a short text of your own, for example a sentence from a historical source or the text you wrote in a low-resource language in 5.a. What does "quality" mean for this classifier, and what doesn't it measure?
4. **Explore all the data (tab 4).** Search for a word or place connected to a topic that interests you, for example *Africa* or *Luxembourg*. How much do you find in the pool, and how much in the training mix? What kinds of texts are they?

Now reflect on the following:

- At which steps were decisions made that affect which pasts the model learns about? Who made them, and on what basis?
- What would a historian need to know about a document to use it as a source? How much of that is in the training data?

35 mins

### 5.c Institutional responses

Communities and institutions are developing responses to these gaps and imbalances.

**Community-built datasets.** Initiatives such as the **Mozilla Data Collective** support datasets that are built by and for communities, so that communities, and not only large companies, decide how their languages and knowledge are collected and used.

**Data governance principles.** The **FAIR principles** (Findable, Accessible, Interoperable, Reusable) aim to make research data easier to share and reuse. The **CARE Principles for Indigenous Data Governance** complement them with a focus on people and purpose:

| Principle | Meaning |
|---|---|
| **Collective benefit** | Data ecosystems should be designed and work in ways that enable Indigenous Peoples to benefit from the data. |
| **Authority to control** | Indigenous Peoples' rights and interests in Indigenous data must be recognised, and their authority to control such data respected. |
| **Responsibility** | Those working with Indigenous data have a responsibility to share how the data are used to support Indigenous Peoples' self-determination and collective benefit. |
| **Ethics** | Indigenous Peoples' rights and wellbeing should be the primary concern at all stages of the data life cycle. |

**Task**

**Part 1:** Explore the [Mozilla Data Collective](https://datacollective.mozillafoundation.org/).

1. What kind of datasets can you find?
2. How does this differ from the way the training data of large models, such as Dolma in 5.b, was collected?

**Part 2:** Explore the page of the [CARE Principles for Indigenous Data Governance](https://www.gida-global.org/careprinciples).

1. Many archives and museums hold records about Indigenous Peoples that were created by colonial administrations, missionaries or anthropologists. What would the CARE principles require before such records are digitised or used to train AI?

20 mins

### Reading/viewing suggestions  

- Madore, F., Hiribarren, V., et al. (2026). For Whom and For What Purpose? A Position Paper on Digital Humanities and AI in African Studies. *ZMO Programmatic Texts*, 16.
- Atari, M., Xue, M. J., Park, P. S., Blasi, D. E., & Henrich, J. (2023). Which Humans? *PsyArXiv*. https://doi.org/10.31234/osf.io/5b26t
- Menotti, G. (2025). The model is the museum: generative AI and the expropriation of cultural heritage. *AI & Society*, 40, 5593–5597. https://doi.org/10.1007/s00146-025-02290-1
- Bowker, G. C., & Star, S. L. (1999). *Sorting Things Out: Classification and Its Consequences*. MIT Press.
- Star, S. L. (1999). The ethnography of infrastructure. *American Behavioral Scientist*, 43(3), 377–391.
- Olmo 3 technical report: arXiv:2512.13961
- Whose Past Gets Encoded? app: https://oberbics-whose-past-gets-encoded.hf.space/
- Prompting Techniques app: https://oberbics-prompting-and-parameters.hf.space/

## 6 Synthetic History: Deepfakes, AI-Generated Images, and the Authenticity of the Past

*Media Literacy*

*Learning objectives:*
* Critically evaluate AI-generated and synthetically altered historical imagery for authenticity and disclosure.

Photographs, films and recordings have long been treated as some of the most direct evidence of the past. Generative AI changes this. **Deepfakes** are images, videos or audio recordings that have been created or altered with AI so that they look and sound real. Their roots go back to the 1990s, when researchers used computer-generated imagery to try to create realistic images of people. The technology advanced in the 2010s with large datasets, machine learning and more computing power. A turning point came in 2014, when Ian Goodfellow and his team introduced *Generative Adversarial Networks* (GANs). From 2017 onwards, open-source tools such as DeepFaceLab brought deepfakes out of research and into everyday use, for creative purposes but also for harmful ones, including non-consensual deepfake pornography.

Today, deepfakes are part of everyday life. In 2024, the World Economic Forum named deepfakes and AI-driven disinformation among the top global risks. According to a McAfee report, 26 percent of people encountered a deepfake scam in 2024, and 9 percent fell victim to one. Voices can now be cloned from a few seconds of audio, entire body movements can be transferred to another person, images and videos can be generated from a text prompt, and real-time systems can generate faces and voices during live calls.

For historians, deepfakes raise specific problems:

| Problem | What it means |
|---|---|
| **Fabricating historical evidence** | AI can generate convincing videos or audio recordings of historical figures saying things they never said. Seeing or hearing something no longer counts as evidence. |
| **Reconstructing the past** | AI can animate historical photographs, recreate voices or depict historical events. This can be useful for museums and education, but it blurs the boundary between documented history and imagination. |
| **Manipulating collective memory** | Synthetic historical footage can circulate as authentic archival material and shape how the public sees events that no one alive has witnessed. |
| **Authenticity and provenance** | Historians must now ask not only *Who created this source, when, and why?*, but also *Was it generated or altered with AI, and how can we establish where it comes from?* |

**Examples**


**1 · "The Man in the Red Bandana" (9/11)**

[![AI-generated image of the Man in the Red Bandana](/assets/images/ai-literacy/red-bandana.jpg)](https://gizmodo.com/never-forget-ai-slop-is-polluting-9-11-history-on-the-internet-as-we-speak-2000810667)

*AI-generated image. Source: Matt Novak, Gizmodo, 11 September 2026.*

Welles Crowther, known as "the Man in the Red Bandana", saved several people during the attacks on the World Trade Center on 11 September 2001 and died there himself. When Donald Trump honoured him with the Presidential Medal of Freedom, the news spread on social media, and with it an AI-generated image claiming to show Crowther during the rescue. No such photograph exists.

[See the post →](https://bsky.app/profile/did:plc:h7qtoo7nxqxarrsijohjhbw4/post/3muzdfmpfcw2s) · [Read the article →](https://gizmodo.com/never-forget-ai-slop-is-polluting-9-11-history-on-the-internet-as-we-speak-2000810667)

**2 · "Auschwitz Children"**

[![AI-generated images of children presented as Holocaust victims](/assets/images/ai-literacy/auschwitz-children.jpg)](https://www.aap.com.au/factcheck/australian-holocaust-survivors-turned-into-ai-clickbait/)

*AI-generated images. Source: William Summers, AAP FactCheck, 31 August 2026. Image: AAP/Facebook.*

AI-generated portraits of children presented as Holocaust victims, shared by Facebook pages. Most of the accounts were run from Pakistan, according to Meta's page transparency details.

[Read the fact check →](https://www.aap.com.au/factcheck/australian-holocaust-survivors-turned-into-ai-clickbait/)

**3 · Deepfakes in the Russia–Ukraine war**

<iframe width="315" height="560" src="https://www.youtube-nocookie.com/embed/PtBoZhqmrfA" title="Deepfakes in the Russia–Ukraine war" frameborder="0" allowfullscreen></iframe>

Since the start of the war, deepfakes have been used as propaganda: videos of Putin and Zelensky appearing to declare the war over, and fake clips claiming to show Ukrainian soldiers surrendering in the east. Investigations attribute these deepfakes to pro-Russian actors, Kremlin-aligned propaganda networks and hacking operations that altered legitimate broadcast streams.

[Open on YouTube →](https://www.youtube.com/shorts/PtBoZhqmrfA)

**4 · "Cooked Bacon for German POWs" (WWII)**

<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/aFSmKlHt0Sc" title="When a Texas Ranch Cooked Bacon for German POWs (WWII Enigmas)" frameborder="0" allowfullscreen></iframe>

An AI-generated "history" video about German prisoners of war on a Texas ranch: one of many emotional, invented WWII stories on YouTube.

[Open on YouTube →](https://www.youtube.com/watch?v=aFSmKlHt0Sc)

**5 · "Spy during WWII"**

The SWR used AI-generated images to reconstruct a daring operation by the US agent Fred Mayer, of which almost no photos exist: an example of AI used openly to reconstruct the past.

[▶ Watch the video on SWR](https://www.swr.de/swraktuell/baden-wuerttemberg/freiburg/fred-mayer-us-spion-ki-kurzfilm-100.html)

**6 · MyHeritage Deep Nostalgia**

A tool that uses deep learning to animate the faces in old family photos, making them move, blink and smile.

[See how it works →](https://blog.myheritage.com/2021/02/new-animate-the-faces-in-your-family-photos/)

### 6.a How to detect a deepfake

There is no single test that reliably detects AI-generated images. Instead, combine several steps:

**The six-step detection workflow**

1. **Inspect the face.** Zoom in on the eyes, ears, teeth and hairline. Look for asymmetric earrings, fused teeth, melted glasses, and hair that smears into the background.
2. **Check lighting and shadows.** A real photo has one consistent light source. If the shadow of the nose falls to the left but the shadow of the neck to the right, you are probably looking at a composite.
3. **Read the metadata.** Load the file into an EXIF viewer such as [Jimpl](https://jimpl.com/). Real camera photos carry rich metadata; most deepfakes don't.
4. **Run an AI detector.** An AI image detector such as the [Hive AI Detector](https://chromewebstore.google.com/detail/hive-ai-detector/cmeikcgfecnhojcbfapbmpbjgllklcbi) gives a probability score, and sometimes shows which regions look generated.
5. **Reverse search the image.** A reverse image search such as [TinEye](https://tineye.com/) can find the original photo, or show where and when the image first appeared.
6. **Cross-check with a tamper heatmap.** A tamper heatmap such as [FotoForensics](https://fotoforensics.com/) uses compression analysis to highlight pasted faces or edited regions.

**Visual clues that still work**

- **Hands and fingers:** extra fingers and warped knuckles still appear in many generated images.
- **Teeth and gums:** fused teeth, missing gum lines or unnatural symmetry.
- **Ears and jewellery:** mismatched earrings, melted cartilage and floating piercings.
- **Text in the background:** signs, licence plates and tattoos often turn into gibberish.
- **Skin texture:** overly smooth skin combined with razor-sharp eyelashes is a classic sign of AI.

**Screenshots and social media downloads.** Instagram, TikTok and X strip almost all metadata when images are uploaded, so the EXIF check is of little use for images found in feeds. Rely more on reverse image search and the tamper heatmap, which also work on re-compressed downloads.

### 6.b Real or synthetic?

Look at the following images. Some are authentic historical photographs, others were generated by AI. Several show the same person or event twice. The captions are the ones under which the images circulate online.

<div style="display:flex; gap:1rem; overflow-x:auto; scroll-snap-type:x mandatory; padding-bottom:1rem;">
  <div style="flex:0 0 70%; scroll-snap-align:start; text-align:center;"><img src="../../assets/images/ai-literacy/A%20British%20merchant%20being%20carried%20by%20a%20Sikkimese%20lady.jpg" alt="Image 1" style="width:100%;"><p><strong>1</strong> · A British merchant being carried by a Sikkimese lady</p></div>
  <div style="flex:0 0 70%; scroll-snap-align:start; text-align:center;"><img src="../../assets/images/ai-literacy/Amy%20Johnson%201930.jpg" alt="Image 2" style="width:100%;"><p><strong>2</strong> · Amy Johnson, 1930</p></div>
  <div style="flex:0 0 70%; scroll-snap-align:start; text-align:center;"><img src="../../assets/images/ai-literacy/Anne%20Frank.jpg" alt="Image 3" style="width:100%;"><p><strong>3</strong> · Anne Frank</p></div>
  <div style="flex:0 0 70%; scroll-snap-align:start; text-align:center;"><img src="../../assets/images/ai-literacy/Anne%20Frank_2.jpg" alt="Image 4" style="width:100%;"><p><strong>4</strong> · Anne Frank</p></div>
  <div style="flex:0 0 70%; scroll-snap-align:start; text-align:center;"><img src="../../assets/images/ai-literacy/Bengali%20woman%20carrying%20a%20British%20merchant%201903.png" alt="Image 5" style="width:100%;"><p><strong>5</strong> · Bengali woman carrying a British merchant, 1903</p></div>
  <div style="flex:0 0 70%; scroll-snap-align:start; text-align:center;"><img src="../../assets/images/ai-literacy/British%20pioneer%20aviator%20Amy%20Johnson%20(1903-1941).jpg" alt="Image 6" style="width:100%;"><p><strong>6</strong> · British pioneer aviator Amy Johnson (1903–1941)</p></div>
  <div style="flex:0 0 70%; scroll-snap-align:start; text-align:center;"><img src="../../assets/images/ai-literacy/Henry%20Ford%20in%20his%20quadricycle.jpg" alt="Image 7" style="width:100%;"><p><strong>7</strong> · Henry Ford in his quadricycle</p></div>
  <div style="flex:0 0 70%; scroll-snap-align:start; text-align:center;"><img src="../../assets/images/ai-literacy/Henry%20Ford%20sitting%20at%20the%20tiller%20of%20his%20quadricycle%20in%201904.jpg" alt="Image 8" style="width:100%;"><p><strong>8</strong> · Henry Ford sitting at the tiller of his quadricycle, 1904</p></div>
  <div style="flex:0 0 70%; scroll-snap-align:start; text-align:center;"><img src="../../assets/images/ai-literacy/Holocaust%20Survivors_1.png" alt="Image 9" style="width:100%;"><p><strong>9</strong> · Holocaust survivors</p></div>
  <div style="flex:0 0 70%; scroll-snap-align:start; text-align:center;"><img src="../../assets/images/ai-literacy/Holocaust%20Survivors_2.jpg" alt="Image 10" style="width:100%;"><p><strong>10</strong> · Holocaust survivors</p></div>
  <div style="flex:0 0 70%; scroll-snap-align:start; text-align:center;"><img src="../../assets/images/ai-literacy/Hurricane%20Helene.jpg" alt="Image 11" style="width:100%;"><p><strong>11</strong> · Hurricane Helene</p></div>
  <div style="flex:0 0 70%; scroll-snap-align:start; text-align:center;"><img src="../../assets/images/ai-literacy/Hurricane%20Helene_2.png" alt="Image 12" style="width:100%;"><p><strong>12</strong> · Hurricane Helene</p></div>
  <div style="flex:0 0 70%; scroll-snap-align:start; text-align:center;"><img src="../../assets/images/ai-literacy/Louis%20and%20Temple%20Abernathy%20in%20the%20early%201900s.jpg" alt="Image 13" style="width:100%;"><p><strong>13</strong> · Louis and Temple Abernathy in the early 1900s</p></div>
  <div style="flex:0 0 70%; scroll-snap-align:start; text-align:center;"><img src="../../assets/images/ai-literacy/Orville%20and%20Wilbur%20Wright%20outside%20their%20home%20in%20Ohio%201910.jpg" alt="Image 14" style="width:100%;"><p><strong>14</strong> · Orville and Wilbur Wright outside their home in Ohio, 1910</p></div>
  <div style="flex:0 0 70%; scroll-snap-align:start; text-align:center;"><img src="../../assets/images/ai-literacy/Phar%20Lap.jpg" alt="Image 15" style="width:100%;"><p><strong>15</strong> · Phar Lap</p></div>
  <div style="flex:0 0 70%; scroll-snap-align:start; text-align:center;"><img src="../../assets/images/ai-literacy/rude%20boys%20in%20Notting%20Hill%201974.png" alt="Image 16" style="width:100%;"><p><strong>16</strong> · Rude boys in Notting Hill, 1974</p></div>
  <div style="flex:0 0 70%; scroll-snap-align:start; text-align:center;"><img src="../../assets/images/ai-literacy/Rude%20Boys1969.jpg" alt="Image 17" style="width:100%;"><p><strong>17</strong> · Rude boys, 1969</p></div>
  <div style="flex:0 0 70%; scroll-snap-align:start; text-align:center;"><img src="../../assets/images/ai-literacy/The%20construction%20of%20the%20iconic%20Verrazano%20Bridge.jpg" alt="Image 18" style="width:100%;"><p><strong>18</strong> · The construction of the iconic Verrazano Bridge</p></div>
  <div style="flex:0 0 70%; scroll-snap-align:start; text-align:center;"><img src="../../assets/images/ai-literacy/Women%20fight%20for%20peace.jpg" alt="Image 19" style="width:100%;"><p><strong>19</strong> · Women fight for peace</p></div>
  <div style="flex:0 0 70%; scroll-snap-align:start; text-align:center;"><img src="../../assets/images/ai-literacy/Wright%20brothers.jpg" alt="Image 20" style="width:100%;"><p><strong>20</strong> · Wright brothers</p></div>
</div>

<p><em>Scroll sideways to see all 20 images.</em></p>

**Task**

1. For each image, decide at first glance: real or synthetic? Write down how confident you are.
2. Now choose four images, including at least two you were unsure about, and apply the six-step workflow from 6.a. Which steps helped, and which didn't?
3. For each image you now think is synthetic, note the clues that gave it away.
4. Did the workflow change any of your first decisions? Which clues were most reliable, and which could you not rely on at all?

<details>
<summary>Need help? Solutions (click to expand)</summary>

<table>
<tr><th>Image</th><th>Real or synthetic</th><th>What to look for</th></tr>
<tr><td><strong>2 · Amy Johnson, 1930</strong></td><td>Synthetic</td><td><strong>Shadows:</strong> her shadow and the wing's fall to the right and back, but the shadow of the left wheel and the block in front of it falls to the left, so there seem to be two light sources. <strong>Lettering:</strong> the registration on the fuselage and under the wing is gibberish. <strong>Plane:</strong> the struts and bracing wires lead nowhere or end in mid-air; the two wheels are different sizes; there is a strange rectangular hole in the engine cowling; her hand merges with the propeller. <strong>Face:</strong> smooth and "plastic", far too sharp for a 1930 photo.</td></tr>
<tr><td><strong>3 · Anne Frank</strong></td><td>Synthetic</td><td><strong>Clothing:</strong> the dress has vertical stripes on the body but a check pattern on the sleeves. <strong>Writing:</strong> the page is covered in illegible scribbles, and the book spines on the right have unreadable pseudo-text. <strong>Objects:</strong> the pens, brushes and pots on the left melt into each other; the picture frame hangs from a wire that isn't attached to anything. <strong>Person:</strong> she looks like a young woman, not a 13–15-year-old girl, and the lighting is like a modern studio portrait.</td></tr>
<tr><td><strong>5 · Bengali woman carrying a British merchant, 1903</strong></td><td>Synthetic</td><td><strong>Anatomy:</strong> the man sits in a chair on her back, yet one of his feet hangs in front of her on the left and the other on the right, which is physically impossible. <strong>Hands:</strong> her hands and arms disappear into the ropes. <strong>Ropes:</strong> they loop and end without being tied to anything. <strong>Colour:</strong> even and glossy, unlike historical colour processes. <strong>Caption:</strong> compare image 1: the woman has changed from Sikkimese to Bengali.</td></tr>
<tr><td><strong>7 · Henry Ford in his quadricycle</strong></td><td>Synthetic</td><td><strong>Technology:</strong> a steering wheel, although the quadricycle was steered with a tiller (compare image 8); a chain hangs from the steering column and leads nowhere. <strong>Wheels:</strong> different sizes and spoke counts; the front wheels don't sit on a common axle. <strong>Lettering:</strong> "FORD" written on the seat. <strong>Background:</strong> the workshop tools melt into shapeless forms. <strong>Face:</strong> smiling and smooth, which doesn't match photos of Ford.</td></tr>
<tr><td><strong>9 · Holocaust survivors</strong></td><td>Synthetic</td><td><strong>Badges:</strong> the triangles and number patches show illegible pseudo-letters ("RM") instead of numbers. <strong>History:</strong> men and women sit together in the same space, although camps separated them; the clean, matching striped uniforms look like costumes. <strong>Fence:</strong> the posts and barbed wire don't connect consistently. <strong>Style:</strong> cinematic colour grading and lighting, like a film still; the faces are posed and theatrically emotional.</td></tr>
<tr><td><strong>11 · Hurricane Helene</strong></td><td>Synthetic</td><td><strong>Dog:</strong> its body is cut off behind the man's shoulder, and its tail reappears separately on the roof to the right. <strong>Reflection:</strong> the water shows a brown shape but no reflection of the man or the dog. <strong>Setting:</strong> the man stands chest-deep in water right next to the roof, yet his shirt looks dry on top and his cap sits perfectly. <strong>Composition:</strong> an overly dramatic heroic pose with a perfectly blurred background.</td></tr>
<tr><td><strong>12 · Hurricane Helene</strong></td><td>Synthetic</td><td><strong>Hands:</strong> the fingers under the puppy merge into each other. <strong>Water:</strong> the girl is soaking wet, but the puppy's fur is only damp and fluffy. <strong>Life jacket:</strong> the strap and buckle don't attach to anything. <strong>Emotion:</strong> an exaggerated crying face, typical of viral AI images. This image was widely debunked in 2024.</td></tr>
<tr><td><strong>13 · Louis and Temple Abernathy in the early 1900s</strong></td><td>Synthetic</td><td><strong>Hats:</strong> the brims dissolve into fringed, fur-like edges. <strong>Motorcycle:</strong> there are two seats that don't fit together, the engine parts melt into each other, and the frame tubes lead nowhere; the right hand rests on a seat floating in the air. <strong>Faces:</strong> modern, smooth and identical-looking. <strong>Screenshot:</strong> the zoom icons at the top right show it was taken from a website, so there is no original source.</td></tr>
<tr><td><strong>15 · Phar Lap</strong></td><td>Synthetic</td><td><strong>Anachronisms:</strong> a Nike logo on the shorts, modern trainers and sports socks, a modern dressage saddle pad and horse boots, all impossible in the 1930s. <strong>Tack:</strong> the reins run from the bit to nowhere; the boy isn't holding them. <strong>Setting:</strong> a dressage arena, but Phar Lap was a racehorse; the proportions between the child and the horse don't fit.</td></tr>
<tr><td><strong>17 · Rude boys, 1969</strong></td><td>Synthetic</td><td><strong>Posters:</strong> the text on the wall is illegible pseudo-writing. <strong>Clothing:</strong> hat brims and collars merge into the background; the tie and pocket square look painted on. <strong>Faces:</strong> symmetrical, smooth and identically lit. <strong>Background:</strong> the crowd is a blur of interchangeable figures.</td></tr>
<tr><td><strong>20 · Wright brothers</strong></td><td>Synthetic</td><td><strong>Plane:</strong> <strong>there is no propeller</strong>; instead, a cowling with fins and a car headlight in the middle. The Wright aircraft had pusher propellers behind the wings. The struts end in mid-air; the wheels are different sizes. <strong>People:</strong> the two men look almost identical and don't resemble Wilbur and Orville (compare image 14). <strong>Background:</strong> a blurred, featureless crowd.</td></tr>
<tr><td>1 · A British merchant being carried by a Sikkimese lady</td><td>Real</td><td>Natural grain and wear; consistent details; plausible clothing and setting.</td></tr>
<tr><td>4 · Anne Frank</td><td>Real</td><td>The well-known smiling portrait.</td></tr>
<tr><td>6 · British pioneer aviator Amy Johnson (1903–1941)</td><td>Real</td><td>A known studio portrait with goggles; natural grain and lighting.</td></tr>
<tr><td>8 · Henry Ford sitting at the tiller of his quadricycle, 1904</td><td>Real</td><td>Matches the actual quadricycle, which was steered with a tiller.</td></tr>
<tr><td>10 · Holocaust survivors</td><td>Real</td><td>Handwritten caption "Waiting – Dachau, 1945" on the print; natural, unposed faces; consistent damage and grain.</td></tr>
<tr><td>14 · Orville and Wilbur Wright outside their home in Ohio, 1910</td><td>Real</td><td>A known photograph; the men match other photos of the brothers.</td></tr>
<tr><td>16 · Rude boys in Notting Hill, 1974</td><td>Real</td><td>Candid scene; natural grain; readable "Dodge Records" sign.</td></tr>
<tr><td>18 · The construction of the iconic Verrazano Bridge</td><td>Real</td><td>Natural grain; consistent details; coherent technical structure.</td></tr>
<tr><td>19 · Women fight for peace</td><td>Real</td><td>Readable, historically plausible banners; consistent crowd; natural grain.</td></tr>
</table>

</details>

40 mins

### 6.c How fact-checkers expose fakes

<iframe width="560" height="315" src="https://www.youtube.com/embed/N-wl6u_ic44" title="Fact check: Can fake Auschwitz images distort Holocaust history? | DW News" frameborder="0" allowfullscreen></iframe>

*Video: [Fact check: Can fake Auschwitz images distort Holocaust history? (DW News)](https://www.youtube.com/watch?v=N-wl6u_ic44)*

**Task**

1. Note two fake images that the video examines, and the clues used to expose each one.
2. Compare these clues with the six-step workflow in 6.a. Which steps did the fact-checkers use?

20 mins

### 6.d The memorials' response

In January 2026, German memorial sites, archives and museums, including the Dachau Concentration Camp Memorial Site, published an open letter calling on social media platforms to act consistently against AI-generated Holocaust distortions.

**Task**

Read the [open letter](https://www.kz-gedenkstaette-dachau.de/en/current-news/offener-brief-konsequentes-vorgehen-gegen-ki-generierte-holocaust-verfaelschungen-auf-social-media-plattformen/).

1. In 3–4 sentences, explain why the memorials say that synthetic images make people doubt authentic historical photographs.
2. The letter makes five demands of platforms. Pick the one you think would work best and the one that would be hardest to enforce. Justify both choices.

<details>
<summary>Need help? Solutions (click to expand)</summary>

<p><strong>1. Why synthetic images undermine trust in authentic photos.</strong> According to the letter, AI-generated content changes how users see history: the more fabricated images circulate, the more people doubt even authentic historical documents. Each fake also devalues the work of memorial sites, archives and research institutions and weakens their credibility. The letter names three drivers: content farms that use Holocaust imagery for clicks and advertising revenue; content that deliberately distorts history, for example by shifting perpetrator and victim roles; and platform algorithms that favour emotional content regardless of whether it is true.</p>

<p><strong>2. The five demands</strong> (paraphrased):</p>
<ol>
<li>Platforms should act proactively against AI content that distorts history, not only when users report it.</li>
<li>History-distorting content should be reportable as misinformation through the platforms' own reporting systems.</li>
<li>Accounts that spread such content should be excluded from all monetisation programmes.</li>
<li>All AI-generated content should be labelled without exception, and removed if the labelling requirement is violated.</li>
<li>Platforms should work with memorial sites, archives and experts to improve detection of Holocaust-related misinformation.</li>
</ol>
</details>

25 mins


### Reading/viewing suggestions  

- DW News (2025). Fact check: Can fake Auschwitz images distort Holocaust history? https://www.youtube.com/watch?v=N-wl6u_ic44
- KZ-Gedenkstätte Dachau et al. (2026). Open letter: Consistent Action Against AI-generated Holocaust Distortions on Social Media Platforms. https://www.kz-gedenkstaette-dachau.de/en/current-news/offener-brief-konsequentes-vorgehen-gegen-ki-generierte-holocaust-verfaelschungen-auf-social-media-plattformen/
- Gizmodo. Never Forget: AI Slop Is Polluting 9/11 History on the Internet as We Speak. https://gizmodo.com/never-forget-ai-slop-is-polluting-9-11-history-on-the-internet-as-we-speak-2000810667
- AAP FactCheck. Australian Holocaust survivors turned into AI clickbait. https://www.aap.com.au/factcheck/australian-holocaust-survivors-turned-into-ai-clickbait/

## 9 The Potential of Generative AI for Historical Sources

*Computational Literacy*

*Learning objectives:*
* Compare established and generative AI approaches to transcription and information extraction, and assess what generative AI makes possible for historical sources.

Over the past lessons, we have looked closely at the biases and limitations of AI. Now it is time to explore its potential. Many historical sources have long been difficult to work with digitally. Handwriting, damaged pages and complex layouts had to be transcribed by hand, and finding out who wrote a document, to whom and where meant reading it closely. Generative AI changes this. Vision models can now read many handwritten and difficult documents, and language models can extract not only names, but the role each person or place plays in a document. This opens up sources that could hardly be searched or analysed before.

In this section, you will use the app [The Potential of GenAI for Historical Sources](https://oberbics-potential-of-genai.hf.space/) to compare an established approach with a generative one in two steps that many historical projects depend on: transcribing documents and extracting information from them.

### 9.a Transcription: Tesseract or vision model?

Before historians can search or analyse documents with a computer, the text has to be extracted from the image: **OCR** (optical character recognition) for printed text, **HTR** (handwritten text recognition) for handwriting. The established tool Tesseract and a generative vision model work very differently.

**Tesseract**

1. **Clean up:** the image is turned into black and white, so the letters stand out.
2. **Find the lines:** the black shapes on the page are grouped into lines of text.
3. **Read the line:** a neural network scans each line from left to right and guesses which letter is at each point.
4. **Put it together:** the guesses are combined into the most likely words.

**Vision model OCR**

1. **Cut into pieces:** the page image is cut into many small squares.
2. **Understand the picture:** the model looks at all the squares together and works out the letters, words and layout.
3. **Translate to "language":** what it sees is turned into a form the language model can read, like words.
4. **Write it out:** the language model writes the text word by word, guessing what most likely comes next.

This is why a vision model often reads more fluently but can also *make things up*. Tesseract's errors are usually visible as garbled letters; a vision model's errors can look like perfectly correct text.

**Task**

Open the [Potential of GenAI for Historical Sources app](https://oberbics-potential-of-genai.hf.space/) and transcribe the same document with Tesseract and with the vision model.

1. Compare both transcriptions with the original image. What can the vision model read that Tesseract can't?
2. What kinds of errors does each method make? Which could you miss if you didn't compare with the original?

20 mins

### 9.b Extracting information: NER or question-answer extraction?

Once a text is transcribed, historians often want to know *who*, *where* and *when*. Here too, an established approach and a generative one work differently.

**NER (named entity recognition)**

1. **Finds all entities:** it tags every person, place and date in the text.
2. **No roles:** it tells you that "Anna Müller", "Karl Weber", "Vienna" and "Berlin" appear, but not who wrote the letter or where it was written.
3. **Fixed labels:** each word gets a category from a fixed list.
4. **Result:** a complete list of names, with no sense of their function in the document.

**QA entity extraction**

1. **Asks a role question:** for example, *Who is the author of this letter?* or *Where was this document written?*
2. **Reads the question and text together:** the model uses clues like the signature, the letterhead, "Vienna, 3 May 1912" or "I, the undersigned…".
3. **Picks the right span:** out of all the persons and places mentioned, it selects the one that plays the role asked about.
4. **Result:** the entity with its function, such as author, recipient or place of writing. It always points to a passage in the text, so the answer can be checked against the source.

**Task**

In the app, run NER and QA extraction on the same document.

1. Which entities does NER find? Does it miss any or label them wrongly?
2. Ask the QA extraction about the author and the place of writing. Are the answers correct? Check the passage each answer points to.
3. Which research questions become possible with QA extraction that NER alone can't answer?

20 mins

### Reading/viewing suggestions

- Humphries, M., et al. (2025). Unlocking the archives: Using large language models to transcribe handwritten historical documents. *Historical Methods*, 58(3), 175–193. https://doi.org/10.1080/01615440.2025.2500309
- The Potential of GenAI for Historical Sources app: https://oberbics-potential-of-genai.hf.space/