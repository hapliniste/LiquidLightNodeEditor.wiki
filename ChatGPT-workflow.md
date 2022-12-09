This project is an experiment on how AI like chatGPT can improve, speed up and facilitate the workflow of a Web dev project.

The goal is to find a workflow that can be applied for any project without changing it.

For now, one of the limitation of ai seems to be its memory is limited in length, so it's important to repeat the important information right before we make a request.

The ideal workflow would be to start with the big idea and the ask the ai to split what it said and ask about each parts, so it can expand on them.

For now, the repeatable workflow go as:
Ask: How to do X?
(ai response)
Ask: make it as a list
(ai list)
Ask: how to do point 1?
(ai detailed response for point 1)
Ask: make it as a list
(ai list)
...

This allow us to make a hierarchical description of each part of the project. This can be practical tasks that we would ask how to code, or more theoric tasks (like defining the goals,...) that the ai could help with but where the work will mostly be on the dev.

If we use openai chatGPT, it will likely forget the main first list once we dwelve deep on a certain points. It's good to repeat the list before asking for the second point.

For the code part, what seems to work pretty well is:
Ask how to initialize the project (console commands),
Ask what the file structure looks like, ask to give the code for the model/domain for item X, 
give the file structure to it and ask to make it a tree,
Ask for implementation for X.

It's important to remind the AI of the file structure and for the relevant source code to be not too far above. 