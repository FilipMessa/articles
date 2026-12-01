# CodeCon Žilina 2026: My First CodeCon

This was my first time at [CodeCon in Žilina](https://www.codecon.sk/zilina/). It wasn’t far, entry was free, and I was curious. What I like about developer events is the moment when someone on stage starts talking about a problem I’m dealing with myself. Sometimes they’re a step ahead and I get an idea of what I could try. Other times they look at the same thing in a completely different way.

![The New Synagogue in Žilina with a CodeCon banner by the entrance.](./photos/new-synagogue.jpg)

The first talk I went to wasn’t about code, though. [Martin Šustek](https://www.codecon.sk/en/zilina/?open=modal-people-martin-sustek-3#speakers) was going to talk about leading people, and I was a bit wary. I was already picturing a hyped-up coach trying to dig some enthusiasm out of me.

## Martin Šustek – People development, leadership training, team building

Martin surprised me with how human and humble he was when talking about leading a team. He reminded me that different things motivate people at work, and that there’s no point expecting perfection, either from myself or from my colleagues.

As I listened, I thought back to one ticket. I criticised the state it had been passed on in and spelled out what that had led to. I also said that part of the responsibility was mine. After all, the ticket had gone through me too. I suggested a change to the process, and we then put it in place.

Even though my objection was aimed at the result of the work, my colleague also took it personally. That difference was what I kept thinking about during Martin’s talk. When I give feedback, it may be clear to me that I’m talking about the state of a ticket. To the person on the other side, it can sound different.

I also took a photo of the slide with three books I’d like to come back to: *Extreme Ownership*, *Leadership Strategy and Tactics* and *About Face*.

![A slide with the covers of Extreme Ownership, Leadership Strategy and Tactics and About Face, with Martin Šustek below it.](./photos/sustek-books.jpg)

## Peter Hraška – Three Prompts for Cinderella: And Who Checks Her Code?

CodeCon had three stages and loads of partner stands. The New Synagogue, which housed two of them, is a beautiful building, although the Titans Stage was a bit noisy for my taste. That’s where [Peter Hraška](https://www.codecon.sk/en/zilina/?open=modal-people-peter-hraska#speakers) gave his *lightning talk*.

Even for a short talk, he put real care into the script and into how the presentation would look. He delivered it with humour, got the audience involved and at the end even had a computer game ready for us. To me, the format of the talk alone showed that when working with AI, we’re often held back by our own imagination.

In between all the technical talks, a playful moment like that went down well. Thanks, Peter.

## Angela Micheli – From Features to Value: Why Customers Stay, Leave, or Grow - and What to Do About It

[Angela](https://www.codecon.sk/en/zilina/?open=modal-people-angela-micheli#speakers) spoke in the café. It was a small space, and if you turned up late, it was hard to get in.

When she asked who we can actually help with our product, I thought of one project. We decided to widen our circle of customers and gradually tried to meet so many different needs that we lost sight of whose problem we were actually solving. In the end, we hit a dead end.

It was only at this talk that I found out *customer success* is a discipline of its own. Angela presented ten principles and wrapped up by boiling them down to five questions I can ask myself as a developer too.

1. Who can I genuinely help with my work?
2. What does that person want to achieve, and how do I bring them closer to it?
3. Who do I share responsibility for the result with?
4. How quickly does the customer feel the first benefit, and can they see it for themselves?
5. How will I know it’s helping them? What can I measure?

![Angela Micheli on stage below her slide “5 principles: where AI can help”.](./photos/micheli-five-principles.jpg)

For me, the fourth question goes hand in hand with *first value fast*. When I’m building a new feature, how soon can the customer use it to solve something they care about? The sooner I check that with them, the better idea I have of what’s worth working on next.

## Juraj Onuška – Tokens under control – Optimizing token usage with headroom

At the talk on saving tokens, what caught my attention most was a test where token usage **went up by 129%**. The task took 2.5 times longer, but the bill ended up **21% lower**. [Juraj](https://www.codecon.sk/en/zilina/?open=modal-people-juraj-onuska#speakers) had handed the reading of large files to a cheaper model. The main agent only got its answer.

![Juraj Onuška next to a slide summing up his version of Spotify’s shunt: −21% cost, +129% tokens, 2.5× time.](./photos/onuska-results.jpg)

I liked how he arrived at this solution. He compared the savings claimed by the authors of various tools with what others had measured. The approach that suited him best was the one Spotify uses in its [*shunt*](https://github.com/spotify/portal-ai-plugins/blob/main/plugins/shunt/README.md) plugin. Juraj built his own version that works without the Portal service.

His results left me with a pretty practical question. For which tasks is it worth waiting longer if I pay less to get them done?

Through Slido, I also asked Juraj about *Code Mode*. It’s an experimental feature in Claude Code that you have to switch on. In this mode, Claude can write a short piece of JavaScript that calls several tools in one step. It can, for example, search a repository, filter the findings and bring back into its context only the lines it needs. Intermediate results like these are exactly where tokens can be saved.

Juraj sees potential in it for programming. For tasks outside code, he thinks this mode could be counterproductive. I knew about Code Mode before the conference, but it was his answer that made me want to try it. I’m now testing it on my own tasks.

## Ondrej Proksa – Company Know-How as MCP: The Context Engine Powering Code, Analysis, and Business Decisions at Muziker

For [Ondrej Proksa](https://www.codecon.sk/en/zilina/?open=modal-people-ondrej-proksa-4#speakers)’s talk, I moved to the Siemens Healthineers Stage in the puppet theatre nearby. I really liked that space. Ondrej showed three ways Muziker uses AI: in development, when working with company data and when talking to customers.

### From ticket to pull request

At Muziker they have an agent called Lili who can go all the way from a ticket to a pull request. A person steps in depending on what the task needs and how sure Lili is of the next step. They also tried giving her a separate knowledge layer on top of the repository. When she worked with the repository directly, she got comparable results. So for development, the repo on its own is enough for now, and the team doesn’t have to maintain anything extra.

Ondrej also showed a code review that got two stars out of five. Lili raised a problem again that the author of the change had already explained to her. The related code was in another repository, and she had no way of checking the explanation. So for reviews, the team now also gives her read access to the repositories linked to the same ticket. And if Lili still can’t verify something, she’s supposed to ask the author.

### What was yesterday’s gross margin?

According to Ondrej’s conference profile, Muziker operates in 50 countries and runs 45 domains. They used to have to write long SQL queries by hand to answer questions about sales. Today they can ask an agent that reaches the data in ClickHouse through MCP.

Ondrej showed this on a seemingly simple question about yesterday’s gross margin. The sales table alone had four columns with the word `margin` in their name. If the agent picks the wrong one, the query returns a number without any error. It just calculates a different margin from the one the person asked about.

![Ondrej Proksa next to the slide “What was yesterday’s gross margin?”, which shows 4 of 135 columns with margin in their name.](./photos/proksa-gross-margin.jpg)

This is where I got interested in what the agent receives along with the data. The MCP layer tells it which column Muziker uses for gross margin and warns it that the usual revenue filter leaves out till receipts. They added guidance like this gradually, based on the mistakes they ran into along the way. In the demo, the agent gave the gross margin including till receipts and added the figure without them for comparison.

### How they answer customers

For customer questions, embeddings have worked well for them. With them, the chatbot can find a question in the FAQ, or among the ones support has already answered, even when the customer has put it in different words. For product search, full-text search with BM25 came out better in their tests. The model turns the customer’s description into a search query that takes into account things like brand, price or availability.

One of the rules on a slide read “Nothing gets silently dropped.” If the search can’t apply one of the filters, it sends the agent, along with the results, a note on which filter it left out and why. When the agent then replies to the customer, it knows which part of the request the search didn’t take into account.

What I liked about Ondrej’s talk was that he also showed how they gradually got to these solutions. And as he pointed out himself, this is how they do it at Muziker today. Tomorrow it may look different.

## Pavel “Michal” Pavlásek – Using Local LLMs to Support Development and Customer Projects

My experience with local models so far fits into one sentence. I got Ollama running on my laptop, tried out a model, and that’s where I stopped. That’s partly why I appreciated how much work [Michal](https://www.codecon.sk/en/zilina/?open=modal-people-pavel-michal-pavlasek#speakers) had put into comparing them.

His testing covered 37 models and six devices, from a Raspberry Pi to a production server. It included programming tasks as well as working with Slovak. Over 1,300 answers were graded by hand. One small thing pleased me too. Michal took the file name of a model and broke it down piece by piece. `35B-A3B`, for example, means the model has 35 billion parameters and uses roughly three billion of them to generate each token. I’d seen labels like that when downloading models, I just hadn’t found the time to find out what they meant.

![Michal next to a slide that breaks the file name unsloth/Qwen3.6-35B-A3B-UD-Q4_K_M.gguf down piece by piece.](./photos/pavlasek-model-name.jpg)

For development, I use Claude Code on a subscription. If I built a customer app that calls Claude through the API, running it would be billed separately, based on usage. That’s where I start thinking about how much the service will cost, what happens to the app if the API goes down, and which of the client’s data I can send to the cloud.

According to Michal, the cloud usually works out cheaper, especially if I’d have to buy my own hardware for a bigger model. Even so, a local model makes sense to me as a backup. When I can’t get to Claude Code, I can still write the code myself. But I work far more efficiently with an LLM. I’d like to try out on my own laptop which tasks a local model could help me keep up my pace on.

## See you next year

I headed home from Žilina pleasantly surprised. Even after a whole day of talks, it gave me a lift to see so many people in one place who enjoy this work as much as I do.

Thanks to the organisers for putting on CodeCon in Žilina, to the sponsors for their support, and to everyone who gave a talk for sharing their ideas, approaches and concrete solutions with us. I’ll be back next year.
