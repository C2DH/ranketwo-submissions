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

*"Style is an algorithm": McDonald's interiors over the years. Source: https://www.reddit.com/r/generationology/comments/1vh642d/mcdonalds_over_the_years/*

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

**Part 3: Two cases.** Look at the following two cases.

![Gemini-generated images of German soldiers in 1943](/assets/images/ai-literacy/gemini-1943-soldiers.jpg)

*In February 2024, Google paused Gemini's image generation of people after criticism of images like these. Source: The Guardian, 22 February 2024.*

![Tweets by Microsoft's chatbot Tay](/assets/images/ai-literacy/microsoft-tay.jpg)

*In March 2016, Microsoft shut down its chatbot Tay within a day after users taught it to post Nazi content. [Video:](https://www.youtube.com/watch?v=Lr4yi9onykg)*

4. The Gemini images were the result of an attempt to make AI outputs more diverse. What does this case show about attempts to fix bias?
5. Tay learned from its conversations with users. What does this case show about where bias can come from?

30 mins

### 1.d Where was the bias created?

The biases you found in 1.c were not programmed in as explicit rules. They come from how AI systems are built. Large language models and image generators are trained in several stages:

**Huge corpus → Foundation model → Fine-tuned model → Aligned model**

First, a foundation model learns from a huge corpus of texts or images. That corpus reflects who has been written about, photographed and translated most often. The model is then fine-tuned on selected examples, and finally aligned through human feedback (RLHF). Bias can enter at each of these stages, and also through the people who use the system.

1. Look again at your results from 1.c, including the two cases. At which stage could each bias have been created? Give reasons.
2. Why are these questions particularly relevant for historians?

<details>
<summary>Need help? (click to expand)</summary>

<div>
The <strong>CEO, nurse and teacher images</strong> and the <strong>DeepL translations</strong> most likely come from the first stage, the <strong>training data</strong>. The huge corpus a model learns from overrepresents some people in some roles: more texts and images show men as CEOs and doctors, and women as nurses. The model learns these patterns as "normal" and reproduces them. Fine-tuning and human feedback can reinforce such patterns or soften them, depending on which examples and preferences were chosen.

The <strong>Gemini case</strong> shows bias created in the <strong>later stages</strong>, through fine-tuning, alignment and the instructions added to make outputs more diverse. These corrections were meant to counter the bias in the training data. Attempts to correct bias are themselves decisions built into the system, for example an instruction to show more diversity. Applied without historical context, such a correction can produce new distortions: in this case, ethnically diverse German soldiers of 1943.

The <strong>Tay case</strong> shows bias created <strong>after training, through users</strong>. Tay learned from its conversations with users on Twitter. Within hours, users deliberately fed it racist and antisemitic content, which it then repeated. Its bias was not in the original training data but came in through interaction after it was released, made possible by a design that let it learn from users without safeguards.
</div>
</details>

20 mins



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

![Embeddings: words such as "cat", "dog", "apple" and "banana" placed in a 3D space, with similar words close together](IMAGE-PATH/embeddings.png)

**Task**

Open the [Search Methods Explorer](https://oberbics-private-search-engine.hf.space). It lets you search historical German and English newspapers using three different ranking methods: **keyword**, **semantic** and **hybrid**.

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

![Network graph of retweets showing two separate clusters, red and blue, with few connections between them](IMAGE-PATH/echo-chambers.png)

*Echo chambers on social media. Source: https://dl.acm.org/doi/10.1145/3159652.3160597*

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

**Task**

Sign in at [chat.eluxemburgensia.lu](https://chat.eluxemburgensia.lu) and ask:

*How did Luxembourgish newspapers write about Luxembourgers who emigrated to America?*

Treat the answer as a secondary account whose method you can only partly see, and assess it in three respects:

1. **Source fidelity.** Open two of the listed articles. Which claims in the answer can you trace to them, and which not? What did you have to check yourself before you could trust it?
2. **Selection.** Compare the retrieved articles with a keyword search on eluxemburgensia (e.g. *Auswanderer*). What did the chatbot's sample miss? How much can this sample tell you about "the press"?
3. **Synthesis.** Where does the answer generalise beyond what its sources support? Would you accept the same sentence in a historian's book?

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

![Worked example: the article annotated with the frames Threat, Burden and Rules](IMAGE-PATH/frame-analysis-worked-example.png)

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



## 2 TITLE

*Learning objectives:*
* [MAIN-LEARNING-OBJECTIVE-HERE]

2-3 paragraphs on the topic of section 2

### 2.a TITLE



### 2.b TITLE


### 2.c TITLE


### Reading/viewing suggestions  


## 3 TITLE

*Learning objectives:*
* [MAIN-LEARNING-OBJECTIVE-HERE]

2-3 paragraphs on the topic of section 3

### 3.a TITLE



### 3.b TITLE


### 3.c TITLE


### Reading/viewing suggestions  