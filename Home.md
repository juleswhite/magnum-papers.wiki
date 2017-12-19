#Introduction
There are lots of patterns for writing research papers. It is critical to understand the difference between these paper patterns. More importantly, it is important to know what the requirements for each pattern of research paper are. Below is a short, non-comprehensive list, of some common research paper patterns.

#The 5min pattern check
Before dashing off an writing your paper, decide what pattern it maps to. After you have figured out which pattern to use, take 5min to map your research to the "what to say" and "typical paper organization" of the pattern.

Example "what to say" mapping:

Quickly finding the geographically closest database entries to a specific latitude/longitude is an important problem in distribution of location-specific map data to millions of smartphones
Existing solutions to the problem that use cloud key/value oriented datastores require generating a single hash value that does not allow searching for the geographically closest database entries with arbitrary precision
We built Super Hashing, which is a new hashing approach that uses a key/value oriented data store and still provides arbitrary precision in geographic proximity queries
Here are RESULTS from experiments that we ran that show that Super Hashing can support arbitrary precision proximity queries with only a 3% increase in response time versus existing hashing approaches
Example "typical paper organization" mapping:

Introduction
Describe geographic searching using a database
Explain that geographic searching is used by millions of smartphone mapping users each day
Point out that existing hashing approaches used for searching only allow you to search with one of a discrete set of search radii and that it means billions of superfluous data entries are sent to phones as a result
Summarize the Super Hashing solution and its key insight of using Oiler reductions to allow for arbitrary precision, which would eliminate sending these billions of superfluous data entries each day
Motivating Example - provides a simple example of a user searching for a gas station on a road trip and how lack of arbitrary precision causes extra data to be sent to the phone
Challenges
Challenge 1: Cloud key/value datastores do not allow multiple inequalities in a single query
Challenge 2: Existing hashing approaches require storing separate hashes for each level of precision
Challenge 3: Etc...
Solution
We developed a hashing approach that uses Oiler reductions and has these 4 steps
Describe step 1 and the rationale behind it
Describe step 2 and the rationale behind it
etc.
Empirical Results
Experiment 1: Comparing the number of superfluous data entries sent to a phone by Super Hashing vs. Geohashing search approaches over a number of different search scenarios
Experiment 2: Comparing Super Hashing to Geohashing response time for a fixed set of search precisions
Experiment 3: Comparing Super Hashing to Geohashing response time when Super Hashing is using arbitrary precision searches
Experiment 4: Comparing Super Hashing database space consumption vs. Geohashing for a dataset obtained from Google
Related Work
B-trees
Geohashing
Non-cloud solutions with SQL
Conclusion
Now, ask yourself, do the experiments in the results section actually support what I am saying in the introduction? Can I use some of the experiments in the results section to illustrate one or more of the challenges? Am I making a claim that isn't proven by one or more of the results? Do the scope of my experiments require stating that my solution works in specific cases (but not necessarily all cases)?

The "would this paper make me mad" check
It is almost inevitable, no matter what you think, that someone else has done something related to what you are doing. A good idea is to put yourself in the shoes of someone that you are listing as prior or related work. Would you be annoyed if you read your paper?

Examples of how to make another researcher mad: 1. Say that your approach is better than another approach but never directly compare against that other approach 1. Say that your approach is better rather than being specific about how it is better -- "better" vs. "uses 10% less memory on average" 1. Claiming that your approach is better but not scoping that claim to situations that you can actually support -- "we ran this experiment that shows we are better" vs. "in 10% overload situations with hard deadlines, our approach will use 20% less memory" 1. Picking a dataset that is obviously favorable to your algorithm and not acknowledging what you are doing -- it's ok if the point is to show that your solution is better in specific circumstances 1. Failing to discuss data points where your solution is not better -- if I ignore that little blip in the graph, readers won't notice it 1. Saying that your solution is the "first", "only", etc. without properly acknowledging related approaches for similar problems 1. Claiming a superior approach and listing some reasons like "increased aspect divisibility" that are never explained or proven -- if I claim something that no one understands, I can make that other approach go away 1. Using qualitative reasoning to say that your approach is better -- "our approach is easier to use" 1. Say that your solution is better and only prove that your solution works

Don't be sloppy when you claim that you are superior to related work. Be very specific and make it clear exactly what the data shows. You are better off stating what the data shows (e.g. 10% faster) than making statements like "better" or "worse". Also, be very clear and acknowledge when you are comparing against a solution that wasn't designed for exactly the problem you are looking at. For example, FOO was designed for QRS, but also happens to work on the problem described in this paper. Although FOO wasn't explicitly designed for this problem, we compared against FOO to show why a solution to this specific problem was needed.

The new solution pattern
When it is used: If you create a new solution to a problem. For example, you developed a new sorting algorithm. Please not the difference between this pattern and the "FIRST solution pattern."

What to say:

BAR is a really important problem
The existing solutions to Q suffer from one or more flaws
We built FOO, which is a solution to Q that doesn't suffer from the same flaws
Here are RESULTS from experiments that we ran that PROVE that FOO does
not suffer from the same flaws AND that FOO is just as good as the existing solutions for cases QRS

Motivation for the structure of the pattern: If there are already existing solutions to the problem, why should anyone care if you created a new solution? How do they know that your solution is an improvement in one or more situations?

Typical paper organization: 1. Introduction - describes the problem, importance of the problem, briefly summarizes prior work / shortcomings of existing approaches, gives a high-level overview of what your solution does differently, and summarizes the results that prove your solution is better 1. Motivating Example - provides a simple example or experiment that can be used to illustrate the problems with existing approaches 1. Challenges - explains a small set of challenges or problems in the context of the motivating example and shows how existing approaches suffer from those challenges 1. Solution - what you did 1. Empirical Results - describes results from experiments that you ran that PROVE your solution is better than prior work in a specific set of cases 1. Related Work - provides an extensive comparison to lots of related work and explains how your solution compares/contrasts with prior approaches 1. Conclusion

Pitfalls to avoid:

Writing a paper that reads like a product spec sheet rather than an explanation/proof of why your algorithm is better -- I only care about why/when/how your algorithm is better, not all of its features
Failing to explicitly spell out what was wrong with prior work.
Failing to provide a set of WELL DESCRIBED concrete QUANTITATIVE metrics for comparing solutions to the problem
Only running experiments that show that your solution works -- rather than -- running experiments to show that your solution is BETTER than prior work
Not scoping your claims to what is actually shown in the results -- "our algorithm is better than prior approaches" vs. "our results show that our algorithm is 3 times faster than prior approaches in these important situations"
Making inaccurate claims like "better" rather than specific claims like "27.8 percent faster response time under 98 percent load"
Not relating the experiments that you ran back to the big picture -- "we ran 10 randomized trials with 30 samples to show that the average k-value was greater than 4" vs. "we ran 10 randomized trials with 30 samples to show that our algorithm will not let the phone company pinpoint your location to within 4 miles, whereas existing approaches would let the phone company know your location to within 10ft"
The FIRST solution pattern
When it is used: If you create the very first solution to a problem.

What to say:

BAR is a really important problem
There has been LITTLE research on this problem, existing related research doesn't completely solve the problem
We built FOO, which is a solution to Q that completely solves the problem
Here are RESULTS from experiments that we ran that PROVE that FOO solves the problem
Why don't you just say that there is no prior research that solves the problem? Well, how do you really know? Have you read every research paper ever written? Of course not! You should always say there has been LITTLE research and explain why the closest related approaches don't solve the problem. If you can explain closely related research and why it isn't a complete solution, you sound much more informed than someone who simply says "there is no other research."

There are rarely any problems that are 100% new. Almost always, someone has done something close, but not quite the same. Explain what has been done, don't claim complete uniqueness.

Motivation for the structure of the pattern: If there are no existing solutions, explain your solution and how you proved that you solved the problem.

Typical paper organization: 1. Introduction - describes the problem, importance of the problem, briefly summarizes prior work / shortcomings of existing approaches, gives a high-level overview of what your solution's unique insight is that makes it work, and summarizes the results that prove your solution works 1. Motivating Example - provides a simple example or experiment that can be used to illustrate the problem 1. Challenges - explains why solving the problem is hard 1. Solution - what you did 1. Empirical Results - describes results from experiments that you ran that PROVE your solution works and under what conditions 1. Related Work - provides an extensive comparison to lots of related work and explains how none of the prior approaches really solved that exact problem like your approach does 1. Conclusion

Pitfalls to avoid:

Claiming that nobody has done anything even remotely related to the problem
Not explaining why the problem is important
Having insufficient detail in your description of the problem
Not explaining why the problem is hard to solve
Failing to provide a set of WELL DESCRIBED concrete QUANTITATIVE metrics that prove your solution works and under what conditions
Only running experiments that show that your solution works in a single case and claiming that it works in all cases
Making inaccurate claims like "good solution" rather than specific claims like "solves for subsets within 100ms"
Not relating the experiments that you ran back to the big picture -- "we ran 10 randomized trials with 30 samples to show that the average k-value was greater than 4" vs. "we ran 10 randomized trials with 30 samples to show that our algorithm will not let the phone company pinpoint your location to within 4 miles"
The question/hypothesis pattern
When it is used: You came up with an important question that needed to be answered. You developed a hypothesis and ran experiments to answer the question and prove/disprove your hypothesis.

What to say:

BAR is a really important question that needs to be answered
Answering BAR would allow researchers to do Q
Here is what we hypothesized the answer was and why
Here are RESULTS from experiments that we ran and how they answered the question
This is what we might have done wrong to skew the results and possibly come up with the wrong answer
A critical part of experimentation is knowing your "threats to validity". What assumptions did you make that could possibly be wrong? What might have gone wrong in your experimentation? A good question/hypothesis paper tells the reader what the experiment was, what the results were, AND why the results might be skewed.

Motivation for the structure of the pattern: If no one has bothered answering this question before, then how do I know it is important? How can I use the results and what are the key assumptions that I better be aware of?

Typical paper organization: 1. Introduction - describes the question, why the question is important, summarizes the experiment that you created to answer the question, and briefly explains the results and their significance 1. Motivating Example - provide an example that shows how useful the answer to the question would be if it was applied to the motivating example 1. Hypothesis - explain what you hypothesized the answer was and relate that hypothesis to the motivating example 1. Experiment Design - explain what you did in significant detail (e.g. someone else should be able to reproduce what you did) 1. Empirical Results - describes results from experiment 1. Discussion of Results - describe what you learned from the results and what you could do with the data 1. Threats to Validity - explain your assumptions and what could have gone wrong 1. Related Work - provides an extensive comparison to results from other related experiments/research 1. Conclusion 1. Links to obtaining code, data sets, etc. for reproducing the results

Pitfalls to avoid:

Not providing downloadable, runnable, experimentation infrastructure to reproduce what you did
Failing to explain the importance of the question
Describing the results without telling the user how to use them
Not having a hypotheis
Explaining the design of the experiment without providing a rational for each element of the design -- "we ran 20 trials" vs. "we ran 20 trials because prior work by Doe et al. 2 showed that 20 trials was sufficient to prove conversion"