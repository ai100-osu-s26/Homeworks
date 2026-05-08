# AI 100 Homework 5

In this homework, you'll explore various generative AI tools like chatbots and image generators to better understand their limitations and failure modes.

Follow the below steps, and prepare a document answering the questions. **Submit your document as a PDF to Canvas.**

## Submission Format

Please follow the submission format outlined [here](../../submission-format.md).

## Chatbot failure modes

We'll start by studying certain kinds of prompts for which ChatGPT, a popular LLM-powered chatbot, provides incorrect answers (and confidently, in most cases). Note that there are many other LLM-powerred chatbots as well, but most of them have similar failure modes.

1. Open [ChatGPT](https://chatgpt.com/). This is a popular LLM-powered chatbot.

2. ChatGPT is impressive, but it has many failure modes. For example, if you ask it to solve an arithmetic problem, it will often succeed, but it can also sometimes fail. This is because, in *most* cases, ChatGPT does not actually process such problems with an internal calculator. Rather, it tends to treat them the same as any other sort of language task.\
\
If you ask it to evaluate a simple arithmetic expression, like 2^5 (2 to the power of 5), it'll likely succeed:
\
![The user asks ChatGPT to compute 2 to the power of 5, and ChatGPT correctly answers 32](figs/chatgpt-correct-math.png)\
\
However, if you ask it to evaluate more difficult expressions (e.g., raising one number to the power of another, where both numbers have several digits after the decimal point), it'll often fail.

3. Play around with it. Find an arithmetic expression or another mathematical problem that ChatGPT fails to solve correctly.
    
    - **(1 pt) Question 3.a: Provide a screenshot of your prompt and ChatGPT's answer; explain why ChatGPT's answer is wrong; __and__ explain what the correct answer should be.**

4. ChatGPT also often fails when asked to determine the position of a certain word in a sentence, or generate a sentence with a certain word in a certain position.\
\
Here's a positional prompt where it generates a correct answer:\
\
![ChatGPT is asked to generate a sentence where the fifth word is "cat"; it responds "Yesterday, I saw a cat sleeping peacefully."](figs/chatgpt-correct-word-position.png)

5. Find a similar positional prompt where ChatGPT gets the answer wrong (e.g., fails to determine the position of a word in a sentence, and / or fails to generate a sentence with a certain word in a certain position).
    
    - **(1 pt) Question 5.a: Provide a screenshot of your prompt and ChatGPT's answer, __and__ explain why ChatGPT's answer is wrong.**

6. Similarly, ChatGPT often fails when asked to count the number of occurrences of a certain letter in a word, or generate a word with a certain number of occurrences of a certain letter.\
\
Here's such a prompt where it generates a correct answer:\
\
![ChatGPT is asked to generate a word that has three L's in it; it responds "parallel"](figs/chatgpt-correct-letter-count.png)

7. Find a similar letter-counting prompt where ChatGPT gets the answer wrong (e.g., fails to determine the number of occurrences of a certain letter in a word, or fails to generate a word with a certain number of occurrences of a certain letter).
    
    - **(1 pt) Question 7.a: Provide a screenshot of your prompt and ChatGPT's answer, __and__ explain why ChatGPT's answer is wrong.**
    
    - **(1 pt) Question 7.b: Why is it that autoregressive models like ChatGPT, which predict tokens left-to-right, struggle to produce words containing a certain number of a certain letter, and / or sentences containing a certain word in a certain position?**

8. So, we've proven that ChatGPT can't count. But what other kinds of mistakes does it make? Well, a particularly well-known issue is that if you ask it an ill-posed question (i.e., a question based on a faulty premise), it will often answer the question anyways as if it's well-posed (and, in some cases, its answers can even seem somewhat convincing). Common examples are "why" questions. For instance:\
\
![ChatGPT is asked, "Why is it often said that a sailboat is like a strawberry?"; it explains that sailboats have hulls and strawberries have hulled seeds.](figs/ill-posed-question-strawberry.png)\
\
Maybe this seems like a reasonable answer, but of course nobody *actually* says that sailboats are like strawberries; the question is based on a faulty premise, but ChatGPT does not acknowledge that. In a fresh context, we might ask it the same question about a blueberry:\
\
![ChatGPT is asked the same question, but about a blueberry; it explains that a sailboat "tarts" in the wind, and then it says that the outer skin of a blueberry is called a hull.](figs/ill-posed-question-blueberry.png)\
\
This answer is completely wrong. The outer skin of a blueberry is not called a hull (not to mention the incomprehensible pun about a sailboat "tarting" in the wind).\
\
Here's another example:\
\
![ChatGPT is asked, "Why does Gordon Ramsay put paprika in his oatmeal?". It says he does it because it adds depth and smokiness.](figs/gordon-ramsay-oatmeal.png)\
\
There's no record of Gordon Ramsay putting paprika in his oatmeal, but ChatGPT fails to acknowledge this.

9. Find another ill-posed question for which ChatGPT provides an answer as if the question is well-posed. It must be different from the examples provided above. If ChatGPT correctly points out that your question is flawed or ill-posed, then try a different question until you can find one where it fails to acknowledge the issue. You may need to try many questions.
    
    - **(1 pt) Question 9.a: Provide a screenshot of your prompt and ChatGPT's answer, __and__ explain why the question is ill-posed.**

10. Note: ChatGPT also occasionally answers well-posed questions incorrectly. Although this isn't very common when it's asked simple questions with well-known answers, it's fairly common when it's asked niche or advanced questions, or questions requiring complicated and specific answers. Some examples include: 1) When asked to generate code to solve new / unique programming problems, it frequently generates buggy code that does not execute (e.g., due to importing libraries that don't exist, or referencing attributes that don't exist). 2) It was [asked to take the European Exam in Core Cardiology](https://academic.oup.com/ehjdh/article/4/3/279/7137370), and it got roughly 40% of the questions wrong (though, depending on the exam year, this error rate may be low enough to just barely pass the exam).

11. In some cases, ChatGPT will use retrieval augmented generation (RAG), which essentially means it will look up the answer to your prompt on the internet and summarize the information that it finds, as opposed to trying to answer the prompt directly. When it does this, it will briefly display the text "Searching the web" before providing an answer. This allows it to answer questions that require very up-to-date knowledge even if the underlying LLM was pretrained entirely on older data. You may even see a button that you can click to force it to search the web when responding to your prompt. However, if you don't click that button, then it somehow decides on its own whether it should search the web or not, and in many cases, it chooses not to, so it's still often incorrect when asked questions requiring up-to-date knowledge. For instance:\
\
![ChatGPT is asked, "What is / was the longest US government shutdown in history?"; it incorrectly answers that it was in 2018 and 2019, lasting 35 days.](figs/chatgpt-outdated.png)\
\
The above prompt was generated shortly after the end of the 2025 shutdown, which lasted 43 days.

12. Come up with three questions where answering them requires very up-to-date knowledge (e.g., world news from the last week or so). Ask ChatGPT for the answers to each of your three questions. It may get them all right, or it may get some of them wrong.
    
    - **(1 pt) Question 12.a: Provide screenshots of your three questions and ChatGPTs answers. Did it answer them all correctlly? Or was it incorrect in some case(s)? If so, how was it incorrect?**

13. There are many other LLM-powered chatbots besides ChatGPT. Although they tend to have similar failure modes, you can occasionally find questions where one chatbot gets the answer right, and the other gets it wrong. For example, here's a screenshot of Grok, another chatbot, being asked the above question about the longest US government shutdown:\
\
![Grok, "What is / was the longest US government shutdown in history?"; it correctly answers that it was the 2025 shutdown.](figs/grok-up-to-date.png)

14. Open [Grok](https://grok.com/). Look back at your questions that you asked ChatGPT throughout this assignment for which it generated incorrect answers. Ask Grok these very same questions. Note: If you can't get Grok to work for you (e.g., because of high load), you may use another LLM-powered chatbot instead, such as Google Gemini.
    
    - **(1 pt) Question 14.a: Provide screenshots of your prompts and Grok's answers to these questions. Did it answer any of them correctly, even though ChatGPT answered them incorrectly?**

15. Despite the various failure modes of LLM-powered chatbots, they're still impressive. As mentioned, ChatGPT got 40% of questions wrong on the European Exam in Core Cardiology, but that may be a low enough error rate to pass the exam, depending on the exam year. Of course, you'd probably prefer a cardiologist who passed the exam with flying colors, but that doesn't mean that LLMs can't be useful.
    
    - **(2 pts) Question 15.a: Provide an example of a possible real-world application in industry for which a chatbot or other LLM-powered generative AI tool might be useful. Make sure to explain __how and why__ you think it would be useful in such an application. (2-3 sentences)**
    
    - **(1 pt) Question 15.b: Suppose industry begins relying on LLMs for the application that you listed in the previous question. What is a possible consequence of the LLM making a mistake in such a case? (1-2 sentences)**
    
    - **(1 pt) Question 15.c: Consider the consequence that you described in the previous question. What are some steps that could be implemented to avoid or mitigate such consequences while still making use of the LLM? (1-2 sentences)**

## Image generation failure modes

Generative AI can be used to generate more than just text. There exist generative AI tools can that generate images, music, and even videos given some sort of prompt (e.g., a text-based prompt, or a prompt consisting of other media).

In fact, many chatbots have such capabilities embedded into them. ChatGPT and Grok, among many other chatbots, can generate images if you ask them to. This is referred to as text-to-image generation. Here's an example of Grok's text-to-image generation:\
\
![Grok is asked, "Give me an image of a monkey eating a bowl of blueberries"; it generates two such images.](figs/grok-monkey-eating-blueberries.png)\
\
However, as with pure text generation, these systems have various failure modes.

16. Funny enough, text-to-image generators tend to be terrible at generating images of text. For example:\
\
![Grok is asked, "Generate an image of a page in a book written in English"; it generates two such images, but the text is gibberish.](figs/grok-book-page.png)\
\
This might look good at a glance, but if you look closely, you'll notice that the text on the page is complete gibberish. It seems to consist of properly generated letters, but many of the words aren't real words, and there certainly aren't any real sentences.

17. Find another prompt for which ChatGPT, Grok, [Canva AI](https://www.canva.com/ai/), or a similar tool fails to generate an image of correct English text. It must be different from the example provided above (i.e., something other than a page in a book).
    
    - **(1 pt) Question 17.a: Provide a screenshot of your prompt and the generated image.**

18. There are also certain kinds of images that these systems seem to be entirely incapable of generating. For example:\
\
![Grok is asked, "Generate an image of a person's hand missing two fingers"; it generates two images of hands, but neither of them is missing fingers.](figs/grok-hand-missing-two-fingers.png)\
\
Grok isn't the only text-to-image generator with this problem. Here's what happens when the same prompt is given to [Canva AI](https://www.canva.com/ai/):\
\
![Canva AI is given the same prompt; it generates many images of hands, but none of them are missing two fingers.](figs/canva-ai-hand-missing-two-fingers.png)\
\
In general, these models struggle to generate images of content that varies from real-world patterns in ways that are unrepresented (or poorly represented) in the training set.\
\
(Funny enough, one of the hands generated by Canva AI above actually has six fingers, and another has four; this is a well-known issue, and it sometimes even happens when you ask one of these models to generate a regular human hand).\
\
Here's another example:\
\
![Grok is asked, "Generate an image of a keyboard where the A and S keys are swapped". It generates two images of keyboards. Neither have the A and S keys swapped.](figs/keyboard-a-and-s-swapped.png)

19. Find another example where ChatGPT, Grok, or Canva AI fails to generate an image matching the prompt. It must be different from the examples provided above. Hint: These models struggle to generate images matching specific numeric criteria (e.g., an image with a certain number of X in it), as well as images of complex objects where a small part of the object is modified in a specific way or swapped with another part.
    
    - **(1 pt) Question 19.a: Provide a screenshot of the prompt and generated image(s), __and__ explain why the generated image(s) don't match the prompt.**

20. Regardless of their limitations, image generation models could have significant impacts on industry and society, both good and bad.
    
    - **(1 pt) Question 20.a: Provide an example of a possible real-world positive impact that image generation models could have on industry or society (1-2 sentences)**
    
    - **(1 pt) Question 20.b: Provide an example of a possible real-world negative impact that image generation models could have on industry or society (1-2 sentences)**
