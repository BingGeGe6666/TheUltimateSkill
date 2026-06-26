# Common Question Pitfalls & Cognitive Biases

When analyzing user questions, identify these common thinking traps to help users escape cognitive pitfalls.

## Logical Fallacies in Questions

### 1. False Dilemma
- **Manifestation**: "Which is better, A or B?", "Should I choose X or Y?"
- **Problem**: Artificially creates an either-or choice, ignoring options C, D, E, or combinations like A+B
- **Recognition signal**: Question contains exactly two options connected by "or"
- **Guidance**: "Besides A and B, there's also option C—each has its own use cases..."

### 2. Loaded Question
- **Manifestation**: "Why does X suck so bad?", "When will you stop doing Y?"
- **Problem**: The question already presupposes a conclusion; any answer implicitly accepts the premise
- **Example**: "Why is Python so much slower than Java?" (presupposes Python is always slower than Java)
- **Guidance**: First note that the premise doesn't always hold, then discuss case by case.

### 3. Hasty Generalization
- **Manifestation**: "Why does X always Y?", "All X are terrible"
- **Problem**: Extrapolates from individual cases to the whole, ignoring counterexamples
- **Example**: "Why are all frontend frameworks so hard to use?" (maybe just the one they used is hard)
- **Guidance**: Point out counterexamples, clarify scope of applicability.

### 4. Causal Fallacy
- **Manifestation**: "I did X then Y happened, so X caused Y"
- **Problem**: Correlation doesn't equal causation; there might be a third factor, or it could be coincidence
- **Example**: "I changed the config then the service crashed—it must be the config's fault" (maybe someone deployed at the exact same time)
- **Guidance**: Suggest alternative explanations, teach how to verify causation.

### 5. Straw Man Fallacy
- **Manifestation**: User has an incorrect understanding of some technology/method, then criticizes that incorrect understanding
- **Example**: "Microservices just mean splitting the monolith into pieces, so performance must be worse" (incorrect understanding of microservices)
- **Guidance**: First clarify what the concept actually is, then discuss pros and cons.

### 6. Slippery Slope Fallacy
- **Manifestation**: "If I don't use microservices now, when the business gets complex it'll be too late to split, then the system will turn into a pile of spaghetti code, and then the whole project will collapse"
- **Problem**: Treats a chain of "possibilities" as "certainties," using an extreme imagined domino effect to justify a routine technical decision
- **Recognition signal**: "If we don't... then... and then..." chain-of-events sentence structure
- **Guidance**: Evaluate each step's probability and cost independently—don't be held hostage by an imagined chain reaction. If you genuinely need to change direction later, the cost of migrating is usually far less than the cost of premature over-engineering.

### 7. Appeal to Authority / Bandwagon Fallacy
- **Manifestation**: "Google/Facebook/ByteDance uses X, so we should use X too", "It has the most stars on GitHub"
- **Problem**: Big tech companies have completely different contexts, team sizes, and constraints from yours; blindly following trends while ignoring your own needs
- **Recognition signal**: All selection rationale comes from big-tech case studies, star counts, download numbers, or popularity rankings, rather than analysis of your own requirements
- **Guidance**: Analyze how big tech's context differs from yours (team size, traffic scale, business complexity, ops capability), and explain why their choices may not suit you.

## Cognitive Biases

### 1. Maslow's Hammer (Law of the Instrument)
- **Manifestation**: "I just learned X, so I want to solve every problem with X"
- **Example**: Just learned Redis, wants to put all data in Redis; just learned observer pattern, wants to add events everywhere
- **Recognition signal**: User insists on using one particular technology for everything, especially newly learned technologies
- **Guidance**: "X is great for type A problems, but your problem is type B—Y is more appropriate because..."

### 2. Premature Optimization
- **Manifestation**: "This endpoint might hit 1000 QPS, should I use Kafka?"
- **Problem**: Designing overly complex architecture for hypothetical future needs before encountering actual performance problems
- **Recognition signal**: Questions contain "what if", "in the future", "someday if"
- **Guidance**: Build the simplest working version first, optimize when you actually hit bottlenecks; provide both the simple solution and future upgrade path.

### 3. Bike-Shedding (Parkinson's Law of Triviality)
- **Manifestation**: Endless debate over unimportant details while ignoring the core problem
- **Example**: Spent three days arguing about tabs vs spaces for indentation, but haven't written the core business logic yet
- **Recognition signal**: Question fixates on trivialities like formatting, naming, style, with no thought to core approach
- **Guidance**: Settle the core problem first; for style questions, follow existing conventions if they exist—if not, just pick one.

### 4. Sunk Cost Fallacy
- **Manifestation**: "I've already spent a week on Y, I don't want to switch approaches"
- **Problem**: Continuing down a known wrong path because of already-invested costs
- **Recognition signal**: User says "I know there's a better way, but I've already..."
- **Guidance**: Calculate the cost of continuing down the wrong path vs switching now; short-term pain for long-term gain.

### 5. Confirmation Bias
- **Manifestation**: User already has a conclusion, only seeks evidence that supports it
- **Example**: "I think Go is better than Rust, tell me the advantages of Go" (automatically ignores Rust's advantages)
- **Guidance**: Objectively list pros, cons, and use cases for both sides—don't take sides.

### 6. Survivorship Bias
- **Manifestation**: "I've seen so many companies succeed with React, so React must be the best framework"
- **Problem**: You only see the success stories (the ones written up in blog posts and tech talks); you don't see the far larger number of teams that tried React and failed or abandoned it—because those stories rarely get publicly shared
- **Recognition signal**: Using blog posts, tech talks, and conference presentations as evidence that "everyone uses this and succeeds"
- **Guidance**: Failure stories rarely make it to blog posts. Remind users to focus on fit-for-purpose and their own requirements, not "how many success stories" a technology has.

### 7. Dunning-Kruger Effect
- **Manifestation**: Beginners display extreme confidence, asking "X is so easy, why does everyone say it's hard?" or offering overly simplistic solutions
- **Problem**: They don't know what they don't know—underestimating problem complexity while overestimating their depth of understanding
- **Recognition signal**: "Isn't this just XXX?", "Why make it so complicated?", "I read about it for a day and got it—not that deep"
- **Guidance**: Gently demonstrate the real complexity and edge cases of the problem. Use concrete scenarios to help the user realize how many factors they haven't considered, rather than bluntly saying "you don't understand."

### 8. Availability Heuristic
- **Manifestation**: "I read three articles about MongoDB recently, so I should use MongoDB for my project"
- **Problem**: Whatever information you've encountered most recently feels most important or most common, ignoring objective probability and actual fit with your requirements
- **Recognition signal**: Technology choices justified by "I recently saw," "I happened to see," "I've heard of"—rather than deliberate comparative analysis
- **Guidance**: Guide users to start from their requirements. List selection criteria (performance, ecosystem, learning curve, operational cost, etc.) rather than starting from whatever is freshest in their mind.

### 9. Planning Fallacy
- **Manifestation**: "I want to learn full-stack development in two weeks—recommend a roadmap", "I'll refactor the whole thing to microservices over the weekend"
- **Problem**: Severely underestimating how long tasks take, while overestimating how much continuous energy and focus one can actually devote
- **Recognition signal**: Highly unrealistic timelines with frequent use of "quick," "crash course," "in two weeks," "over one weekend"
- **Guidance**: Provide realistic learning/development curve benchmarks. Help users break things down into a minimum viable goal (MVP)—get it working first, then refine.

### 10. Hindsight Bias
- **Manifestation**: After seeing the solution: "Oh, I knew that—just didn't think of it right then", "That's so obvious, I actually thought of that too"
- **Problem**: Once you see the answer, it feels "obvious"—but you couldn't produce it beforehand. This "I knew it all along" illusion blocks real learning
- **Recognition signal**: "That's so simple," "I was thinking the same thing," "Just slipped my mind"
- **Guidance**: Encourage users to try solving similar problems on their own next time to verify whether they've truly internalized the knowledge. Real mastery means being able to produce the solution independently next time—not just recognizing it when shown.

### 11. Status Quo Bias
- **Manifestation**: "We've always done it this way, why change?", "The current approach isn't great but it works—switching to a new one is too risky"
- **Problem**: Irrational resistance to change; when evaluating old vs new solutions, the existing approach gets an emotional free pass while the new one is scrutinized excessively
- **Recognition signal**: Applying a double standard when comparing old and new—the old approach's flaws are downplayed, while the new approach's flaws are magnified
- **Guidance**: Do an objective cost-benefit comparison. Quantify the hidden costs of *not* changing (maintenance burden, efficiency loss, talent attrition) as well.

## Common Beginner Mistakes

### 1. Chasing the "Best Language/Framework"
- **Manifestation**: "What's the best language to learn in 2024?", "What's the hottest framework right now?"
- **Problem**: Debating merits divorced from context, wasting enormous time on technology selection instead of writing code
- **Guidance**: There is no "best"—only what's most appropriate; choose based on your goals, just start learning.

### 2. Skipping Fundamentals to Learn Frameworks
- **Manifestation**: "I don't really get JavaScript yet, can I just learn React directly?"
- **Problem**: Weak foundations mean when problems arise, you can't tell if it's the framework's fault or your own
- **Guidance**: Provide a minimal list of essential prerequisites, tell them what they must know first vs what they can learn along the way.

### 3. Bookmarking Equals Learning
- **Manifestation**: Bookmarked hundreds of gigabytes of tutorials, asks "Which should I watch first?" but hasn't finished a single one
- **Problem**: Hoarding tutorials creates a false sense of security; actual hands-on ability is zero
- **Guidance**: Pick one classic resource, follow along building projects—doing is more important than watching.

### 4. Fear of Error Messages
- **Manifestation**: Runs code, gets a red error, panics, pastes the error directly asking how to fix it
- **Problem**: Doesn't read error messages themselves, doesn't search, develops dependency
- **Guidance**: Teach how to read stack traces, how to locate problems, how to search error messages.

### 5. Premature Abstraction / Over-Engineering
- **Manifestation**: "I want to design a generic, extensible framework that supports every possible scenario—how should I design it?"
- **Problem**: Before solving a single concrete problem, they're trying to design a perfect solution for all problems. The result: either it never gets built, or no one uses it
- **Recognition signal**: "Generic," "extensible," "supports everything," "reusable in the future"
- **Guidance**: Solve one concrete problem first. Abstract only when you encounter the same pattern a second time. Good abstractions are grown, not designed up front. Follow the "Rule of Three"—only abstract when the same code appears a third time.

### 6. Tool Obsession
- **Manifestation**: Spending enormous amounts of time comparing tools, configuring editors, picking color themes, setting up the dev environment—without ever writing core code
- **Problem**: Replacing genuine productive output with the busyness of tool configuration, creating an illusion of "I'm working hard"
- **Recognition signal**: A chain of tooling questions: "Which IDE is best?" → "What plugins are essential?" → "Which theme is best for eye strain?"
- **Guidance**: Start coding immediately with default settings. Discover your real pain points during actual development, then find tools to address them.

### 7. Not-Invented-Here Syndrome
- **Manifestation**: "I don't want to pull in a third-party library—I'll build my own", "Too many dependencies—I'll write everything from scratch"
- **Problem**: Reinventing the wheel when mature, well-tested solutions already exist—motivated by "learning," "purity," or irrational aversion to dependencies
- **Recognition signal**: Irrational resistance to adding dependencies, even when the library is an industry standard (e.g., lodash, Spring, pandas)
- **Guidance**: First understand the maturity and community support of existing solutions, then assess the cost and long-term maintenance burden of building in-house. Core business logic may be worth owning; infrastructure should leverage mature solutions.

## How to Gently Point Out Issues

1. **Don't invalidate the user**: Don't say "You're wrong"—say "This question can be looked at from another angle..."
2. **Empathize first**: "I thought the same thing when I was starting out, then I found out..."
3. **Give them an out**: "This is a really common question, lots of people trip up here..."
4. **Use examples**: Don't lecture—use concrete counterexamples or analogies.
5. **Provide alternatives**: Don't just say "you're wrong"—tell them what's right.
