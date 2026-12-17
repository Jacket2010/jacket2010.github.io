---
layout: post
author: Gavin Van Horn
tags: [cscc]
---

### [Survival of the Best Fit]

One of the motivating factors was to improve the hiring process. At the beginning of the game, it was having me manually look at the candidates and hire them, gradually requiring more hires, with a lower time limit to do so. This led to missing key candidates.

The model looked at things like overall skill and ambition, which I factored into my manual hiring. Outside of this, the only other good aspects I see from the game come from the end. After the machine learning exhibits major bias, there are several screens and a table of contents that walk through how bias was implemented into the algorithm, and what can be done to prevent it. It also discussed ways in which biases can go undetected.

On the onset, when I was making the hires, I was primarily hiring orange people instead of the blue people. When the model was implemented, it followed that trend and were rejecting qualified blue applicants. This led to articles about hiring bias when machine learning was used. The data that was used to train the models, cv_all.zip, was not properly analyzed and cleaned to prevent this negative bias from the model.

I would advise to not let it automatically make the decisions without human review. In the game when the algorithm was implemented, there was no human input, and the machine was making all the decisions. Even slight human input could’ve helped to limit the negative bias that the algorithm was exuding. I would also advise, and seriously stress, the importance of ensuring, and double checking, that the overall data is clean and bias free. I would suggest that multiple people review it from diverse backgrounds when building it, because unconscious bias can go undetected. It could also be worthwhile to review the rejected applications just to make sure that nobody was improperly rejected. In the case of the game, there was an applicant that I would have hired, but due to biases in the data, they were rejected. If I could have reviewed it after the fact and overridden the results, things could have been slightly different.
