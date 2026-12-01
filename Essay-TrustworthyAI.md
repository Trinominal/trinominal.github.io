# Essay Trustworthy AI - by dr. Vincent de Wit 
[[08-11-2026]]

In this essay I want to talk about trustworthy AI in about 2-5 pages. I want to give a rather surface level overview of how I think about it and would solve it however I will use math where warranted. 

As we have seen as AI improves the case of trustworthy AI becomes more and more important. Where before AI was mostly sci-fi there are now real world examples of AI and problems involving trustworthiness of AI systems. Of course some of these problems have been surfacing already with the coming of: computers, the internet, and other information system technologies. However even though many eyes are now focused on LLM's AI is bigger than just LLM systems. 

## The big separation in the field of AI

A big discussion still surrounds the dichotomy of data driven and symbolic systems. These two have been given various names connections versus rule-based or sub-symbolic versus symbolic. However I personally like to look at it as automatically instantiated systems via training versus axiom based logics. The dichotomy for me mostly vanished when I realised that most logics and mathematics occurs within the boundaries of First Order Logic (FOL). Therefore both categories are just doing things in FOL. This is also why I opted for automatically instantiated versus axiom based. Both can be said to be about particular sets or bases (kb's) of formulas that the model entails. Then some set $\Gamma$ of new formulas is combined with it and we then find output formulas entailed by their conjunction. Looking at it this way to me it feels like the separation dissolves, and I feel like I can talk about models in FOL without loss of generality (an example of this would be nice).

## What do we expect from trust in AI?

The trust problem is often shown in sci-fi movies: deus ex machina, IRobot, 2001 a space oddisey, automata, Megan, Terminator. In those movies mankind has reached a point where they can construct robots or humanoid robots that can operate autonomously and that often have intelligence rivaling or surpassing human intelligence. Also mostly they still have a design such that they follow instructions of humans and are not allowed to harm humans. This topic has noteably been explored by Asimov, leading to the so-called: Laws of Asimov. .... laws ... . In his books and the movie IRobot problems arising from these laws are considered. 

The problem of trust is one not strange to humans as we often have to trust one another. We use our language to communicate complex information to other people and trust that they understand. But more relevant is that we also delegate tasks to other people. In those cases we expect the one to who the task is delegated to complete the task and if they don't then problems can arise from that for the rest of the group. ---If some people go hunting and one person is in charge of collecting wood for a fire but reject his obligation and instead goes swimming then the group will have a problem for the night and dinner.--- Similarly when humans will delegate tasks to autonomous AI agents then expectations will be raised and improper resolution of those expectations can lead to problems.

Of course the biggest risk that can be named is that the development of these systems may lead to the extinction of humankind through AI that attacks humans. Also various other similar risks can be named that involve AI and the extinction of humankind, for example due to a war between two factions that use AI but leads to extinction. Or the investment of a lot of resources into AI destabalizing eco-systems leading to extinction etcetera. However it is also possible that we need AI to solve civilization problems like managing the growing economy due to population growth.

How should we think about this given where we are and what we know?


## Formal foundation

Some of these topics are very large and difficult to think about in a way of let's understand everything and then solve it. Instead we need a bit of a simple mathematical description of the systems that we consider so that we have something to work with. The autonomous AI system is often called an agent, where agent can also mean a human or anything that can be given a form of agency; we can call them artificial agents in case of AI or AI agents. The agent can take input from its environment (sounds, vision, taste; the five senses) and it can generate output modifying its environment. The agent also has internal elements that allow it to generate outputs and interpret inputs. 

To give the agent some space for implementation we can say that given an input it will consider various outputs possible and some it will consider permissible as output while other outputs it will consider as not permitted. This is a generalization of the idea of a function where one input can now have multiple outputs (i.e. the permitted possible outputs). The agent will "choose" one some how and so it will operate as a function.

Just to connect with the LLM's of today. We can recognize this schema in the behaviour of them as we give them a prompt and they give a text back as output. However in a "fresh" thread or chat we do find that the same prompt may give a different response. It should be noted that it also depends on the LLM you use as some will build a secondary "hidden" input that is joined to your prompt which may be modified by earlier interactions of you with the agent. 

Here maybe a note on the concept: time; may be in place. Although time for us humans is a very natural and always present factor to the extent that we assume it in everything, for computer systems time may be understood differently. They generate the output and print it on the screen. ---not sure what I wanted to do with this bit---

Mathematically we can thus talk about a set of possible inputs $I$ and a set of possible outputs $O$ that are connected by relation $D$. There may be other information next to the direct input however that can be joined to the input, i.e. the secondary info that is combined with the prompt. Although it is difficult to generate all possible outputs beforehand we can talk about it in this way theoretically. For $i\in I$ and $o\in O$ we then have $(i,o)\in D$ if the agent considers output o a possible and permitted output given input i.


## Thinking about the trust problem

The trust problem is about agents trusting other agents, but also about what each agent is permitted to do given what other agents would consider permissible for it to do. When we consider the case of a multi-agent system various interactions can be imagined. The agents can collaborate, or work against each other (adversarial), or they may do both to various degrees at the same time, or lastly they may be malfunctioning; maybe there are more possibilities or nuances. We also need to account for these varying parameters. 






