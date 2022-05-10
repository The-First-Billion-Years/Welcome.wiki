## How to write a scientific paper
 - ["Writing Scientific Papers in Astronomy"](https://arxiv.org/abs/2110.05503) by Johan H. Knapen, Nushkia Chamba, Diane Black.

    > Writing is a vital component of a modern career in astronomical research. Very few researchers, however, receive any training in how to produce high-quality written work in an efficient manner. We present a step-by-step guide to writing in astronomy. We concentrate on how to write scientific papers, and address various aspects including how to crystallise the ideas that underlie the research project, and how the paper is constructed considering the audience and the chosen journal. We also describe a number of grammar and spelling issues that often cause trouble to writers, including some that are particularly hard to master for non-native English speakers. This paper is aimed primarily at Master's and PhD level students who are presented with the daunting task of writing their first scientific paper, but more senior researchers or writing instructors may well find the ideas presented here useful. 

- ["The Elements of Style"](https://daoyuan14.github.io/elos.pdf) by Strunk & White.

    An old book on clear writing style. Here's an online version of an old edition. It is quite prescriptive but it is short and I think the guidelines in Section III are very useful to keep in mind when writing.


## **Introductions**

- Gonzalo: When writing the introduction, when do you start worrying about all the citations to the literature? Is it better to write the whole introduction first ,and then back up all your claims with references? Or maybe you do it differently... I dont think there is a correct answer to this, but some input would help
    - Victoria: This is a good question, and I think 1) it's hardest for your first paper because you're less familiar with the literature and 2) it can be done in several different ways. I usually start without references, unless I happen to know them off the top of my head. I usually say what I think is true, and then go back and fill in the references (or have mentors help-- this is an area where it's much more efficient to have Charlotte and I tell you where to look or start looking than you feeling around blindly by yourself). I'd also recommend sending early drafts to whoever you're sending drafts to-- they'll likely have good suggestions for places to start
    - Charlotte: This is a great question. I agree with everything Victoria said. I usually try to just write the text first, but I leave notes for myself in places where I know I need citations. I use this latex macro

        ```latex
        \newcommand{\NB}[1]{\textbf{\color{red} #1}}
        ```

        to add red text e.g.

        ```latex
        \NB{CITE}
        ```

        Then I’ll go back and fill in the citations, or ask my collaborations for suggestions for citations. As Victoria said it’s often much more efficient to ask collaborators or mentors for citation suggestions, especially when you’re working in a new area.


## Funding/acknowledgements

Include the following in all publications:
> [Your name] acknowledges support by the VILLUM FONDEN under grant 37459 and by the Danish National Research Foundation through grant DNRF140