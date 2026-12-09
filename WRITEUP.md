# COMP 440 HW3 write-up

Name: Laurice Jimu

Type each answer after the `>` under its question. An answer can run over several lines, but a blank line
ends it: to start a new paragraph, put a line with just `>` between the two. In a table, fill every cell
of every numbered row. Claude may paste a program's output where a question asks for it, but never an
answer. The homework page ticks a step when every answer in its section is filled in.

## Learning goals

In this homework you will:

- Understand what makes a program an *agent*. You will study a language model that picks the next Wikipedia search query, reads the page that comes back, and decides when to stop.
- Gain hands-on experience with the loop around the model by writing it yourself: its tools, its instructions, and its limit of 12 lookups.
- Compare the agent with two simpler methods on your claims, and measure how effective each one is.
- Check the agent's evidence yourself, and decide whether accuracy alone is a fair measure of it.

For extra credit, in Part 3, you find out why the agent fails on your claims, make one change, and see where Wikipedia, which is written by its volunteer editors, is thin, out of date or wrong.

# Part 0: Set up and check one claim

## 0a. Get your copy running

There is nothing to write for this step except your name, after `Name:` at the top of this file.

## 0b. Ask the model to assess a claim without tools

What verdict did the model give (*supported*, *refuted* or *doesn't say*), and what reason did it give? Quote the lines of the output that show them.

> doesn't say, It's explanation was: " I can't confirm from memory who composed "Persian Surgery Dervishes" or what that composer's birth date is, so I can't determine from English Wikipedia whether the claim holds." 

## 0c. Give it one search

Which Wikipedia page did it read? Quote the line of the output that shows it.

> 2. read(title='Frank Zappa')
      -> Page: Frank Zappa Frank Vincent Zappa (December 21, 1940 – December 4, 1993) was an American musician, actor, satirist, filmmaker, and activist. In a career ..

Did that page settle the claim correctly? If not, why do you think the search led there?

> The page did not settle the claim correctly because this search does not mention Persian Surgery Deriveshes. Instead of searching that up, the model thought it better to search up a man who might or might not have composed it. Not so wise when you have just one search query. 

## 0d. Run the agent and read its trace

In one or two sentences, how did the agent get from the claim to its verdict? Point to the trace entries by their numbers.

> In number 1, the agent searched up the composer of the persian surgery dervishes, which was really smart to begin with. Then in 2 it read the name, after finding that in 3 it goes to the wikidata which I suppose is like the metadata for every article including sort of the facts behind the wikipedia page in question, sort of like when you take a photo it has metadata of location phone etc. I thought that step was pretty neat and smart. Then to confirm the claim, in 4 it read Terry's wikipedia page and once it found Persian Surgery Dervishes in that the verdict was supported and hence 5. 

Which lookup would you have done differently, and how? If none, which one surprised you?

> I was surprised at the separate reading of the page on the author Terry Riley even though the agent had already figured it out. That was an extra layer that I don't think I would've done. I would've taken what I found in the wikidata at face value (that's if I even knew how to find the wikidata to begin with)

Describe Wikidata briefly. Why may it be important to this task?

> quoting from above: wikidata which I suppose is like the metadata for every article including sort of the facts behind the wikipedia page in question, sort of like when you take a photo it has metadata of location phone etc. 
>
> After asking claude about it, my initial hunch was correct, it's facts stored in three parts, an item, a property and a value. And this is very important to the task because it allows facts to be sorted faster and for us to know which facts are presented in each wikipedia page and which are not. 

# Part 1: How the agent works

## 1a. Design the loop

Your loop should repeatedly call the model with the message history so far, and ask for its next step. It should check whether the model has given an answer yet. If not, it should make the lookups that step asks for, and add what they return to the history. It should also pay attention to whether the loop has reached its limit: a claim that runs out of lookups cannot be decided. One limit is set for you: 12 lookups for a claim.

The Background and an example outline are under 1a on the homework page, and in [instructions/part1.md](instructions/part1.md#1a-design-the-loop).

Write your outline of the loop in the code block: what it remembers, what it repeats, and every way it stops.




>Remembers: The conversation history (messages), lookup count and budget (steps and max_steps), saved read/wikidata text (read_so_far), rejected answer count (rejected), warning flags (reminded and out_of_steps_sent), and step log (trace).
>
>Repeats: Sends the history and tools to the model, reminds it once if it skips calling a tool, runs lookups if steps remain, checks submitted answers against saved text, and sends all tool results back in one turn.
>
>Stops: When the model refuses (DECLINED), stops calling tools after a reminder (NO_ANSWER), submits a valid answer (ACCEPTED), gets rejected MAX_REJECTED times (REJECTED_TOO_OFTEN), or requests another lookup after already being told it ran out of steps (RAN_OUT).


List each thing your loop remembers from one turn to the next, and say what would go wrong without it.

 
>Without messages, the model would most likely forget the claim and repeat the same searches forever. 
>
>Without steps and max_steps, the loop could never enforce the all important lookup limit. 
>
>Without read_so_far, it could not verify whether the model's quoted evidence came from an actual page or not. 
>
>Without rejected, reminded, and out_of_steps_sent, a stuck model would keep getting the same warnings indefinitely instead of stopping. 

Addition for Q3: 

>Before the loop starts repeating:

>Set the count of input and output tokens to zero.

>Right after the loop asks the model:

>Add the reply's input and output tokens to the running count.

>At every stop (when returning an answer, running out of lookups, or any other stop):

>Return the token count along with the answer or no verdict.
 


Now open `reference_loop.py` and compare it with your loop. Describe one difference in implementation and the resulting effects on agent behavior.

> The key difference here is that my loop has a special way of determining the maximum number of steps that I designed depending on level of difficulty of the prompt whereas in reference_loop.py, max_steps defaults to a single fixed constant (MAX_STEPS) for every claim. 
>
>The resulting effect is that my agent may be more resource effective compared to the refference agent. 

## 1b. Be the agent

The claim: "Vic & Anthony's Steakhouse is located at the American casino that was combined with the California Club. The casino is owned by Landry's, Inc."

List your lookups, in order. Ask Claude to paste every column but the last from `runs/part1/lookups.jsonl`. Type "Why you chose it" yourself.

| # | Tool | What you asked for | Why you chose it |
|---|---|---|---|
| 1 | search | Vic and Anthony's Steakhouse | Logical first step |
| 2 | read | Vic & Anthony's Steakhouse | Needed more Info|
| 3 | search | American Casino combined with California club | Didn't find anything about american casino, wanted to find out|
| 4 | read | Vic & Anthony's Steakhouse, section: History | Searching history to find the story of the american casino california club merge |
| 5 | wikidata | Vic & Anthony's Steakhouse, property: past owners | Testing out how wikidata works|
| 6 | search | Landry's Inc | Looking for info on Landry's and a hint at the Cali club issue |
| 7 | read | Fertitta Entertainment | Digging for more context |
| 8 | read | Landry's | Reading the search I made in 6|
| 9 | read | Landry's, section: casinos | Looking for info on the casinos |
| 10 | read | Landry's, section: Gold nugget casino | Wasted search, misquoted |
| 11 | read | Landry's, section: Golden Nugget casinos | More info on Casinos, couldn't find a verdict |

What is your verdict on the claim, and which sentence or sentences from what you read is it based on?

> Doesn't say is my verdict - Whilst what I read confirmed that Landry's Inc owns several casino's and vic & Anthony's , I did not have enough data to prove taht it's located at the casino that was combined with the california club.

## 1c. Watch the agent work

List the three traces you read closely. At least one should be a claim the agent got wrong (if it got any wrong).

| # | Claim (first few words) | Articles | Did it match the dataset's label? | Did it get there for a good reason? Why or why not |
|---|---|---|---|---|
| 1 | Scotland holds both|2| yes |Yes, it followed a trail to get there and still chose not to affirm it which was the right decision. |
| 2 |Vic and Anthony's Steakhouse |4| yes|Yes, it verified every link in the chain across multiple articles basically confirming the steakhouse is inside the Golden Nugget Las Vegas, that the casino was combined with the California Club in 1973, and that it is owned by Landry's, Inc. |
| 3 | Four operas are among |2|No |The agent actually read the right pages and correctly noticed that Penderecki's Wikipedia article lists orchestral and choral pieces not his operas,as his best-known works, even though the dataset's label says supported.|

Which trace did you find most interesting, and what did the agent do well or badly in it?

> The third trace was the most interesting because the agent searched really badly at first, wasting five turns on overly specific queries before finally just searching "Prelude for Clarinet". Once it actually opened the pages though, it read really carefully and caught that Penderecki's best-known works aren't his operas, so it refuted the claim for a totally valid reason even though it didn't match the dataset.

## 1d. Write the agent's instructions

What changed in the agent's traces after you wrote your instructions? Give one claim as an example.

> After adding new instructions, my agent searched much more efficiently and stopped wasting turns guessing pages that don't exist or sections. The flip side though is that it also became a bit too quick to infer unstated details. For example, on the Arkady Raikin claim, the before run took 8 lookups because it tried reading a fake "Satirikon Theatre" page and a non-existent "Family" section before rightly answering doesn't say, whereas the after run cut those wasted reads down to 6 lookups, but wrongly stretched the text to call Konstantin the "youngest son" and changed its verdict to supported.

## 1e. Start the full run, and predict

Predict the share of claims each version will get right (its verdict matches the dataset's label), as a percentage. A guess is fine; the reasons are what I grade.

| Version | 2 articles | 3 articles | 4 articles | Why you think so |
|---|---|---|---|---|
| No tools | 50%|42% |30% |With no tools at all, the model is relying strictly on well known, stored facts. So the more complex the claim gets, the poorer it becomes.|
| One search |65% | 53%|40% | A single search gives a glimpse of a look that helps identify the main entity but one query can not fully get enough data to make a judgement on several claims|
| Agent |85% | 79% | 72%| I am expecting a higher accuracy here because the agent can run iterative searches, use wikidata for fast facts and read several sectioins from different pages. So it's accuray doesn't drop as fast as the claims get more complex|

How many lookups will the agent make per claim, on average? Why?

> 6-8 per claim, based on the data a 2 article claim typically takes about 4 or 5 lookups (one or two searches plus reading the target articles or checking Wikidata), while 3 and 4 article claims require chaining multiple searches and section reads together up toward the 8 or 12 lookup budget limit

# Part 2: The agent against the baselines

## 2a. Compare accuracy

Ask Claude to paste the report of your full run, from `runs/part2/report.txt`, into the empty block below.

```
Share of claims where the verdict matched the label:

                          no-tools  one-search       agent
HoVer, 2 articles         19/34       18/34       21/34   
HoVer, 3 articles         23/33       16/33       27/33   
HoVer, 4 articles         18/33       17/33       20/33   
All                       60/100      51/100      68/100  

HoVer, supported          13/50        1/50       27/50   
HoVer, not supported      47/50       50/50       41/50   

Average per claim:

                         lookups   seconds
no-tools                     0.0       3.5
one-search                   2.0       4.4
agent                        4.6       7.7
```

How do the results compare with your predictions? Where were you furthest off? Use the numbers from your run, by number of articles.

> My predictions underestimated the "no tools" baseline and overestimated the agent, while landing very close on one-search. 
>
>No-tools: Scored 55.9% (19/34) on 2 articles, 69.7% (23/33) on 3 articles, and 54.5% (18/33) on 4 articles, absolutely beating my 50%, 42%, and 30% guesses across the board, with the biggest misses on 3 article and 4 article claims.
>
>One-search: Scored 52.9% (18/34), 48.5% (16/33), and 51.5% (17/33), staying within 5–12 points of my 65%, 53%, and 40% guesses.
>
>Agent: Scored 61.8% (21/34), 81.8% (27/33), and 60.6% (20/33). It beat my 79% guess on 3 articles, so I was furthest off on 2-article and 4-article claims, and lookups averaged 4.6 instead of 6–8.

Does the gap between the agent and the one-search baseline grow with the number of articles? What in the claims or the traces explains what you see?

> Not really, the gap spikes from 8.9 percent on 2 articles (61.8% vs. 52.9%) to 33.3 percent on 3 articles (81.8% vs. 48.5%), then drops right back to 9.1 percent on 4 articles (60.6% vs. 51.5%). One-search stays stuck around 50% because 2 lookups can't cover multiple pages, so it just defaults to "doesn't say" every time (getting 100% of not supported claims by accident and only 2% of supported ones). 4 article claims pack in extra hops and trickier comparisons where it misses a link or falls back to "doesn't say"

The no-tools baseline read nothing. How did it do, and what does that tell you about these claims?

>It actually got 60.0% without reading anything, beating one-search (51.0%), because it got 94% on not supported claims and only 26% on supported ones. That shows a lot of the false claims in this dataset have obvious mistakes the model catches from memory (like saying the 1814 Battle of Paris was against "Meiji Japan" or calling a soccer player a Dutch province). Plus, whenever it isn't sure about obscure details, it just guesses "doesn't say", which automatically counts as right for not supported claims.

## 2b. Check the evidence yourself

Fill in one row for each of the first five claims in your full run, in the order of the claims file, where the agent's verdict is *supported* or *refuted*.

| # | Claim (first few words) | Agent's verdict | Matched the dataset's label? | Does the quoted evidence support that verdict? | Why or why not |
|---|---|---|---|---|---|
| 1 |Gregg Rolie and Rob Tyner, | refuted | No | yes| The quote and the claim contradict, the quote says Greg Rolie is an American keyboardist but claim is that he is not|
| 2 |Patrick Mercer was suspended|refuted |no | yes|as per the quote he resigned on 29 april 2014, this supports the refuting claim even though the dataset labeled it supported |
| 3 | This man directed the film Eve's | supported|yes |not sure, it's mixed | The quote prove that Paul directed Eve's Leaves and Jacques directed Break of day but nothing actually proves that Sloane directed less musicals.|
| 4 | Queen Medb of the Connacht made | supported|yes |yes | the quote backs up the claim, it shows that Medb invaded Ulster and Ulster Scots is spoken there|
| 5 | John McTiernan is | refuted| Yes| Yes| As per the quotes, Vonda McIntyre is not mentioned as starring in it, this directly refutes the claim |

Of the five, how many matched the dataset's label, and for how many of those does the quoted evidence support the verdict?

> 3 out of 5 matched. Only 2 of those quoted evidence that supports the verdict. It looks like in Q3 the agent guessed the comparison from the absence of musicals on Paul's page rather than quoting real proof, pretty neat. 

Is accuracy alone a good measure of this agent? Why or why not?

> Accuracy alone is not enough because as pointed by what I discovered alone, accuracy does not tell us if the agent used clever guesswork or actually found the proof. Also, there is some overreliance on the dataset lables it looks like for claims 1 and 2 the agent found exact wikipedia quotes proving the claims were false but accuracy penalized it bc the dataset had them labelled as supported. 

# Part 3 (extra credit): Why the agent fails, and one change

## 3a. Sort the failures

Fill in one row for each of the first eight failures in your full run, rows 1 to 8 of the claims table for runs/part2 with "Result" in "The agent" box set to "does not match the dataset's label (any reason)". If you have fewer than eight, fill a row for each and delete the rest.

| Row | Claim (first few words) | Your label | The entry of the trace that shows it | Is the dataset's label right? (yes, no or can't tell) | Claude's label |
|---|---|---|---|---|---|
| 1 | Gregg Rollie and Rob Tyner| dataset's label is wrong| 3|no | the dataset's label is wrong (entry 3) |
| 2 |Patric Mercer was suspended| dataset's label is wrong|4 |no | misread (entry 4) |
| 3 |Spawn, a fictional character | Wikipedia missing or wrong|3 |yes | wrong page (entry 5) |
| 4 | No. 11 Squadron RAAF| Wikipedia missing or wrong| 2 |yes| Wikipedia is missing or wrong (entry 2) |
| 5 | CamCutter was first revealed |quit too early|2 |yes | forced a verdict (entry 3) |
| 6 | Moonwalk is a 1988 autobiography|dataset's label is wrong | 4|no | the dataset's label is wrong (entries 3 and 4) |
| 7 | the people who migrated|Wikipedia missing or wrong |2 |yes | wrong page (entry 5) |
| 8 |The main character portrayed |misread (i think) | 5 |yes | misread (entry 5) |



Where did you and Claude disagree, and who do you think is right?

> We disagreed on 4 of the 8, (2,3,5and 7) 
>Row 2 (Patrick Mercer): I labeled it dataset's label is wrong since he resigned before the recommended suspension happened; Claude called it misread. I think I'm right because a recommended suspension isn't an actual suspension.
>Rows 3 & 7: I said Wikipedia missing or wrong (Wikipedia removed the Spawn detail and deleted Tiantan Stadium); Claude said wrong page from the search outputs. I'm right since those facts no longer exist on Wikipedia.
>Row 5 (CamCutter): I said quit too early , while Claude said forced a verdict. Claude may be right here, jumping to refuted without a contradiction is forcing a verdict. But I would argue that's also quitting too early, it couldv'e continued. This makes me see the limitation in the way I designed my agent earlier where it decides it's own lookup budget at the beginning because things like this can then happen. 

Which kind of failure was most common? If no kind repeats, say which failure you will aim at in 3b, and why.

> Even though data label is wrong and wikipedia missing are most common (tied in number) I will aim at the quit too early because of the idea I just had in 3a where maybe that design to begin with forces the agent to quit early. There may be a way to teach the agent to check more carefully first without it counting towards the lookup budget? 

## 3b. Make one change

What did you change, and why did you expect it to help?

> With the hopes of fixing the problem of the agent quitting too early, I raised the minnimum lookup budget to 6.

How many of your evaluation claims did the agent match before the change and after it? Which of your failures from 3a now match?

> It overall actually performed worse. It matched 68 before and 63 after the change, meaning it dropped by 5 overall even though average lookups raised slightly from 4.6 to 4.9. None of the 8 failures listed in the table above now match sadly. But I noticed one that wasn't in the table that flipped to become a match it starts with "The Bragg–Gray cavity theory was..". 

Quote one claim the agent matched before the change and not after it, if there is one, and say what you think happened. If there is none, say so.

> "American Christopher Townsend..."
>
>Before the change, the agent rightly answered doesn't say because Wikipedia didn't confirm his nationality. After the change, digging further led it to verify his Iron Man 3 credit and jump to supported, overlooking that he is British, not American.

## 3c. Write it up

What does the agent's loop add over one search, what does it cost, and when would you not use an agent for a job like this? Use your numbers from Part 2 and Part 3.

>The loop lets the agent connect evidence across multiple sources and self-correct when a first lookup misses, raising accuracy from 51% to 68% (and from 2% to 54% on supported claims).
>
>That flexibility costs roughly double the lookups (4.6–4.9 vs. 2.0) and time (7.7–9.3s vs. 4.4s) per claim in Part 3. I wouldn't use an agent for simple, single-lookup facts, high-volume tasks with tight latency or token budgets, or incomplete knowledge bases where extra searching just causes overthinking (which dropped accuracy to 63% in Part 3).

What did your claims show you about Wikipedia as a source? Where it was thin or wrong, why might that be, given who writes it?

>Wikipedia is great for big, well-known topics, but it's not really representative of the more nich topics and always changing, so older datasets like HoVer easily fall out of sync with live pages.
>
>In my 3a failures, volunteer editors had trimmed out the Spawn detail (Row 3), deleted the page for Tiantan Stadium altogether (Row 7), or left minor unit details thin on No. 11 Squadron RAAF (Row 4). Because Wikipedia is written and policed by unpaid volunteers enforcing notability rules and deleting unsourced trivia, niche details quietly disappear or never get added in the first place

Your numbers rest on 100 claims. Which of your conclusions would you trust on another 100 claims, which might be chance, and what would you measure to find out?

>On a different set of 100 claims, I'd still trust the big gaps: the agent beating one-search overall (68% vs. 51%), one search basically never finding enough proof to mark claims supported (2% vs. 54%), and the agent taking about double the time and lookups.
>
>The smaller differences—like dropping 5 claims from Part 2 to Part 3 (68% to 63%), no-tools beating one-search (60% vs. 51%), or the 3-article claims scoring way higher than 4-article ones (81.8% vs. 60.6%)—could honestly just be luck or weird dataset labels when you're only looking at 30 to 50 claims at a time. To be sure, I'd run the same setup on a much bigger batch (like 500+ claims), run it a few times to see how much the scores bounce around, and check whether the quotes actually match the verdict rather than just relying on the dataset label

## Extra credit

### Find where Wikipedia has changed

Two claims where the agent's quoted evidence supports its verdict and today's Wikipedia disagrees with the dataset's label. If you read ten of the agent's wrong answers and found fewer than two, fill each remaining row with the closest case you found, and say in that row that it is not a clear case.

| # | Claim (first few words) | The dataset's label | What today's Wikipedia says | What changed on the page, if you can tell |
|---|---|---|---|---|
| 1 | Spawn, a fictional character who Mustafa Shakir... | supported | Today's Spawn page says Todd McFarlane created him, and Mustafa Shakir's page doesn't mention Spawn at all, so the agent answered doesn't say. | Editors removed the line about Mustafa Shakir wanting to play Spawn from his bio sometime after 2017. |
| 2 | The people who migrated during the Northern... | supported | Today's Wikipedia doesn't have a page for Tiantan Stadium anymore, and the Chinese dining article says Greater China instead of part of a country, so the agent answered doesn't say. | The Tiantan Stadium article from 2017 was deleted, and the intro of the Chinese dining page got rewritten to say Greater China. |

What does this tell you about using a fixed dataset to judge a system that reads a live source?

> Using a fixed 2017 dataset to grade an agent that reads live Wikipedia mixes up real agent mistakes with pages that have simply changed since 2017. When editors delete articles, cut out trivia, or rewrite sentences over the years, the agent gets marked wrong even when it accurately reports what Wikipedia says today. So raw accuracy against an old dataset makes the agent look worse than it really is unless you also check whether its quotes actually back up its answer.

### Fifth tool: BigQuote (Wikiquote)

I added BigQuote(title, section=None) as a fifth tool to search and read pages from Wikiquote (en.wikiquote.org).

| Run | Overall accuracy | BigQuote calls |
|---|---|---|
| runs/part2 (baseline agent) | 68/100 | 0 |
| runs/extra/bigquote (before instructions update) | 68/100 | 0 |
| runs/extra/bigquote2 (after instructions update) | 66/100 | 1 |

>Before I updated instructions.md, the agent never used BigQuote (0 calls, 68/100 accuracy) because Wikipedia and Wikidata already covered the encyclopedia facts in HoVer. After I added a hint telling the agent to try BigQuote when Wikipedia is missing something, it called BigQuote once and the verdict stayed doesn't say. Accuracy went from 68/100 to 66/100 not sure why though. 

When do the two sources disagree?

>Even though they didn't clash directly on these 100 claims, Wikipedia and Wikiquote disagree in a few common ways. First, Wikipedia covers way more topics (almost every notable actor, stadium, or historical event), while Wikiquote only has pages for people, movies, or books with notable quotes, like how Mustafa Shakir has a Wikipedia page but no Wikiquote page. Second, Wikiquote separates verified quotes from Misattributed or Disputed sections and tracks exact primary-source wording, whereas Wikipedia might use a paraphrase or skip a quote completely. Third, both sites are edited by volunteers on different schedules, so one site might still have a cast credit or background detail that the other site already deleted.

How should the agent decide which to believe?

>The agent should match the tool to the type of claim. It should trust Wikipedia and Wikidata first for biographical facts, dates, geography, and general encyclopedia claims, since HoVer comes from Wikipedia and Wikipedia has stricter sourcing rules for general facts. It should trust Wikiquote first when a claim is actually about who said a quote, the exact wording from a book or movie, or whether a famous quote is misattributed. If one source has a specific cited section (like Wikiquote's Misattributed section) and the other only mentions something in passing, it should go with the more specific one. Finally, if both sources directly contradict each other on a basic fact without clear proof, the agent should just answer doesn't say instead of guessing.

## Answers to questions the update removed

An update to the homework removed these questions. My answers to them are kept here as I wrote them.

What does your loop send to the model on each turn? Give the line numbers in `my_loop.py`.

> Lines 113–114 , It sends the model type, token limit, system instructions, list of tools available and running message history  

What are the ways your loop can end? Give the line number of each.

> It can end everytime we have a return finish(...) which I saw 5, 
> Lines 120 - the model refuses to answer prompt
> Lines 123 - not sure why here 
> Lines 137 - 138 everything seems to be okay, and model manages to respond convincingly
> Lines 143-144 the model's answer fails validation Max_Rejected times
> Line 151 , my twist, model runs out of budget for lookups
