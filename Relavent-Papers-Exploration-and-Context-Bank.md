## Twitch 
* ### [Categorizing Live Streaming Moderation Tools: An Analysis of Twitch](https://jc926.github.io/Jie_Cai/paper/moderationtools.pdf)
Jie Cai, New Jersey Institute of Technology, Newark, USA, Donghee Yvette Wohn, New Jersey Institute of Technology, Newark, USA
> Analyses the volunteer moderators on Twitch and their evaluation of the platform's moderation tools but also provides implications for bots and algorithm design

* ### [Toxicity Detection is NOT all you Need:Measuring the Gaps to Supporting Volunteer Content Moderators through a User-Centric Method](https://arxiv.org/pdf/2311.07879)
Yang Trista Cao, Lovely-Frances Domingo, Sarah Ann Gilbert, Michelle Mazurek, Katie Shilton, Hal Daumé III
> Might be relevant to the why behind the paper but only briefly mentions Twitch. 

* ### [(In)visible moderation: A digital ethnography of marginalized users and content moderation on Twitch and Reddit](https://journals.sagepub.com/doi/full/10.1177/14614448221109804)
[Hibby Thach](https://journals.sagepub.com/doi/full/10.1177/14614448221109804#con1) https://orcid.org/0000-0002-0520-0218 [kthach3@uic.edu](mailto:kthach3@uic.edu), [Samuel Mayworm](https://journals.sagepub.com/doi/full/10.1177/14614448221109804#con2), […], and [Oliver Haimson](https://journals.sagepub.com/doi/full/10.1177/14614448221109804#con4) https://orcid.org/0000-0001-6552-4540+1[View all authors and affiliations](https://journals.sagepub.com/doi/full/10.1177/14614448221109804#tab-contributors)
> Provides insight into the biases that content moderation systems / tools may have and an insight into the moderation tools that Twitch and Reddit have. 

* ### [Hate Raids on Twitch: Understanding Real-Time Human-Bot Coordinated Attacks in Live Streaming Communities](https://arxiv.org/abs/2305.16248)
[Jie Cai](https://arxiv.org/search/cs?searchtype=author&query=Cai,+J), [Sagnik Chowdhury](https://arxiv.org/search/cs?searchtype=author&query=Chowdhury,+S), [Hongyang Zhou](https://arxiv.org/search/cs?searchtype=author&query=Zhou,+H), [Donghee Yvette Wohn](https://arxiv.org/search/cs?searchtype=author&query=Wohn,+D+Y)
> Describing Hate-raid attacks and a potential need for content moderation for this niche attack on live streamers. 
<br/>
<br/>
<br/>

## General Papers on LLMs and Automated Content Moderation
### 1. Watch Your Language: Investigating Content Moderation with Large Language Models
_Deepak Kumar, Yousef Anees AbuHashem, Zakir Durumeric_

**Paper Summary**: 
* Aims to measure the precision of publicly available LLMs on rule-based community moderation and toxic content moderation tasks against human moderators on subReddit platforms and their ability to provide explanations for these moderation actions 
* Rule-based moderation: Priming LLM with the subreddit's community rules then from a balanced dataset of non-moderated content and moderated content (created by Chandrasekharan et al. study), ask model to rate how violative comment is (1-5) and if LLM would moderate this content. Comparing this with 'ground-truth' of human moderation from Chandrasekharan's dataset. 
* A need for customisable content moderation systems for each platform with specific content, context, and community norm needs: Found that while accuracy and precision where relatively high for certain subreddits like r/movies and r/OldSchoolCool : 81.5% and 76.3% accuracy + 0.95 and 0.82 precision.... r/askscience and r/AskHistorians demonstrated 38.5% and 41.7% accuracy. Study concluded a need for context in these subreddits centred around discussions with experts and some levels of interpretation of the facts presented (Gilbert 2020)
> * Found a higher rate of false negatives than false positives: 86.9% of all errors vs 13.1% of all errors for GPT3.5 tests
* Using Fiesler et al. (2018) to classify Reddit rules into 3 categories: restrictive, prescriptive, and format related rules to which the LLM seemed to most likely to moderate via restrictive rules 87% of the time. However, the error rates across the rules ( which would provide insight into which rules would help precision of moderation for the model) did not differ significantly-- restrictive at 18.5%, prescriptive at 15.9%, and formatting at 16.9%. 
* Interestingly, 48% of the false positives seem to be reasonable actions for moderating content where human reviewers had missed these violations. "49% of the false negatives were due to GPT-3.5 missing a personal / identity attack." Missing context issue was corrected by prompting the model with the 'parent comment' in the comment thread. This led to 35% of errors corrected-- 40% of false positives and 6% of false negatives. 
### **Points based on toxicity detection**
* Investigated publicly available LLMs: GPT-3, 3.5, 4, Gemini Pro, and Llama 2 against a SOTA baseline provided by Jigsaw Perspective API priming each with Perspective's definition of toxic content: “a rude, disrespectful, or unreasonable comment that is likely to make someone leave a discussion” (Google Jigsaw 2018). 
* LLMs like GPT models outperformed at accuracy of 0.71-0.73 against Perspective at a max accuracy of 0.66 and threshold of 0.5. Gemini Pro achieves accuracy of 0.7 and greatest recall at 0.86. Finds a potential plateau "at toxic content detection for larger models" 
* Prompt Sensitivity: 0.85 vs 0.69 precision when providing toxic content definitions as opposed to not.
* Thresholding classifiers towards higher recall or precision on use-case (Kumar et al. 2023) and (Saveski, Roy, and Roy 2021): Toxicity ROC curves of OpenAI and Google (0.77-0.81) outperform Perspective API (0.76) in AUC and a strong correlation found between GPT3.5-4 with human reviewers) 
* False positives often caused by content caught on uses of poor language (profanity, slurs) and stereotypes (34%) even in the context of neutral situations. False Negatives found to be missed by the implicit threats towards generalisations of communities or individuals that the model may miss.  

#### **Context on the 'world of AI-Assisted Content Moderation':** 
> * Automated CM tools via delegation, scale, third-party tooling are some newfound ways that LLMs can contribute to CM but seems to require human review in the content of grey areas. <br/> (Kuo, Hernani, and Grossklags 2023; Maand Kou 2023; Atreja et al. 2023; Lai et al. 2022; Jiang et al.2023; Han et al. 2023) 
> * Providing a lens of transparency such that explanations for moderated content seem to promote prosocial behavior. <br/> (Ma and Kou  2023; Choi and Lee 2023; Jhaver, Bruckman, and Gilbert 2019). 
> * Chandrasekharan et al.'s 'Cross-mod' (2019) a system highlighting users with good community guidelines compliance in their sub communities for mod roles in subreddits alongside the automated moderation system which showed promise from its human reviewer-like precision. - Dataset of subreddit comments
* Detecting Toxic Content:
> * De facto classifier -> Google's Jigsaw Perspective API (Xia et al. 2020; Kumaret al. 2021; Lambert, Rajagopal, and Chandrasekharan 2022;Kumar et al. 2023)
> * DeBERTa classifier trained with contrastive learning (Hanley and Durumeric 2023)
> * Prompting local LLMs like T5, GPT2-M, and GPT2-L can improve performance on toxicity related tasks (He et al. 2024) 
> * GPT-3 for identifying hate speech (Chiu, Collins,and Alexander 2021; Schick, Udupa, and Sch ̈utze 2021) + detecting hate speech in English (Li et al. 2023) and Por-tugese (Oliveira et al. 2023)
> * Dataset taken from Kumar et al. (2021) with 107k comments sourced from 3 social media platforms: Reddit, Twitter, and 4chan. Each comment rated on a likert scale of not toxic to very. 


**Differentiators**: 
* _Uses OpenAI's GPT models (3, 3.5, 4), Google's Gemini Pro, and Meta's LLAMA to implement an automated content moderation system / pipeline_
* Testing precision as well as robustness of platform-provided automated content moderation tools
* _Because of the use of publicly available LLMs, tested stability of model over time on GPT3.5 and found a decrease in median recall from 0.63 to 0.4 and median precision from 0.75 to 0.83_


<br/><br/><br/>
### 2. LLM-Mod: Can Large Language Models Assist Content Moderation?
_Mahi Kolla, Siddarth Salunkhe, Eshwar Chandrasekharan, Koustuv Saha_ 


**Paper Summary**: 
* Investigated the extent of LLM-based moderators' ability to reason a variety of policy violations from a pool of comments on Reddit and claims a need for moderation beyond the 'typical': hate speech, abuse and / or trigger warnings + community violations 
* Platforms generally rely on human moderation and reports so much so that human fatigue, interpretation, and human error seem to require a "consistent read of the rules or an impartial judge"... to support them in the low post-to-moderator ratios
* Utilizing an LLM mod in subreddits, identified cases of content in violation of community guidelines as well as the need for human review and evaluated the model's performance and found that publicly avail models like GPT and Gemini are unable to consistently detect violating posts but performs well in identifying non-violating posts
* Rule-passing and Rule-violating (obtained via Manual Selection, Manual Writing, and AI-Generation) posts were used to test the LLM: 
> * Current community context and forum activity was not tested as no additional context was provided
> * LLM-mod was able to provide a 92.33% accuracy on determining rule-passing posts with clear judgement and justification.
> * Human emotion based rules such as "Posts cannot express a neutral stance" or "Don't be rude or hostile to others"
> * Potentially Discriminatory Jokes that require external context did not serve the model well to detect a 'clever play on words' or an actual violation. 
* Rule-violating posts: Very poor performance of 43.10% accuracy such that the "high true negative rate of allowing good posts" may be misleading and the model have a bias towards allowing posts. Found that it was a need for increased and varying levels of reasoning: 
> 1. Keyword Association: implementing common keywords within the community rule definition when priming the LLM. 
> 2. Stance Analysis: A need for greater analysis instead of keyword detection

**Key strengths and weaknesses:**
- Defining key terms: the model is able to take in the priming stage of defining custom rules for a community and apply them to simple examples of violation
- Identifying problematic parts of a post: Given a specific rule and that a post is in violation, model seems to be able to identify reasons why
- However, model easily wavers in its decision to either identify a post as violating or non-violating. When questioned on its confidence, it seems to backtrack. Model also does not use concrete language and may highlight problematic areas but will not clearly label the content as non-rule-passing. 

#### **Context on the 'world of AI-Assisted Content Moderation':** 
* Prior work that has explored other automated moderation techniques involving LLMs and NLP methods but seem to base them on word-ban classifiers and are unable to provide a lens of transparency: 
> **Mentioned twice: Also provides insight to system designs on autoMod research** [Eshwar Chandrasekharan, Chaitrali Gandhi, Matthew Wortley Mustelier, and Eric Gilbert. 2019. Crossmod: A cross-community learning-based system to assist reddit moderators. Proceedings of the ACM on human-computer interaction 3, CSCW(2019), 1–30.] <br/>
> [Manoel Horta Ribeiro, Justin Cheng, and Robert West. 2023. Automated content moderation increases adherence to community guidelines. In Proceedings of the ACMwebconference 2023. 2666–2676.] <br/>
* Noted Kumar et al. on leveraging LLMs for toxicity detection
* Prior work on fine-tunning LLMs that may lead to overfitting for content moderation: <br/>[Huan Ma, Changqing Zhang, Huazhu Fu, Peilin Zhao, and Bingzhe Wu. 2023. Adapting Large Language Models for Content Moderation: Pitfalls in Data Engineering and Supervised Fine-tuning. arXiv preprint arXiv:2310.03400 (2023).] 


**Differentiators**: 
* _Used Reddit and subreddits as its main platform for investigation_
* Focus on other platforms such as Discord and Twitch
* _ Already existing content from subreddits to test the accuracy and precision of the model_
* Implementing collection of toxic content from datasets and nlp methods
* _ Focuses on the human interaction with LLM moderation tools such as multi-step prompting as a real-world workflow for human moderators to utilize autoMods_ 
* Focusing on the robustness and efficacy of content moderation systems already provided. 
