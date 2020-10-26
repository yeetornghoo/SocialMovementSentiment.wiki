# Dataset Detail
Task Page: https://www.humanizing-ai.com/emocontext.html \
Dataset: https://aka.ms/emocontextdata  \
Dataset Size: 30,160 Records \
Repository Folder: dataset/labeled/SemEval2019_Task3

# Preliminary Check
### Data Cleaning and NLP Tasks
Perform [Data Cleaning](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Data-Cleaning) and check the class
* Step 1: Translation (30,013 Records)
* Step 2: Data Cleaning (30,013 Records)
* Step 3: Spelling Correction (30,013 Records)

![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/count.jpg)

* Step 4: Rename the columns name to Plutchik's (30,013 Records)

![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/count_p.jpg)

# Preliminary Test 
The dataset is executed by using [Lexicon](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Fine-Gain-Sentiment-Classification-By-Lexicon). Table below shows the comparison of the original mood and newly labeled mood.

| Dataset | NRC| DepecheMood++ | Emo SenticMood |
| ------------- | ------------- | ------------- | ------------- |
| anger (5,496) 🤏 | anger (2296) | angry (481) | anger (2) |
| joy (4,202) 🤏 `happy` | joy (5920) | happy (116) | joy (24464) |
| sadness (5,453) 🤏 `sad` | sadness (3734) | sad (231) | sadness (1070) |
| others (14,862) |  |  |  |
|  | anticipation (2576) |  |  |
|  | disgust (568) |  | disgust (9) |
|  | fear (1083) | afraid    149 | fear (6) |
|  | surprise (274) |  | surprise (498) |
|  | trust (5212) |  |  |
|  |  | amused (8763) |  |
|  |  | annoyed (1137) |  |
|  |  | dontcare (1284) |  |
|  |  | inspired (17269) |  |

### Accuracy Check
#### NRC
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/bar_sameval2019_vs_nrc.png)

#### DepecheMood++
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/bar_sameval2019_vs_dpm.png)

#### EmoSenticNet
![](https://github.com/yeetornghoo/SocialMovementSentiment/blob/master/dataset/labeled/SemEval2019_Task3/img/bar_sameval2019_vs_esn.png)

## References / Citation