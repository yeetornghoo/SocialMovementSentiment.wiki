## Project Plan
Please see [here](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Project-Plan) for the project plan timeframe

## Setup Development Environment
The technology stack for this project is mainly by using Python. Please refer to this [wiki](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/Development-Runtime-Environment) to set up the development environment

## Lexicon Library Classification Experiment
Following benchmark datasets are download from various source, to be executed by the Lexicon to compare the accuracy. Please click on the link to see the result.
### Labeled Benchmark Dataset
- [SamEval 2018 Task 1: Affect in Tweets](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/SamEval-2018-Task-1:-Affect-in-Tweets)
- [SamEval 2019 Task 3: EmoContext: Contextual Emotion Detection in Text](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/SamEval-2019-Task-3:-EmoContext:-Contextual-Emotion-Detection-in-Text)


cd C:\workspace\SocialMovementSentiment
git pull
XCOPY C:\workspace\ideal_backup C:\workspace\SocialMovementSentiment /K /D /H /Y
git add .
git commit -m "upload from SamEval2019"
git push
XCOPY C:\workspace\ideal_backup C:\workspace\SocialMovementSentiment /K /D /H /Y
### Unlabeled Live Dataset
- [#BlackLivesMetter Tweets (Batch 1)](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/%23BlackLivesMetter-Tweets-(Batch-1)) 
- [#BlackLivesMetter Tweets (Batch 2)](https://github.com/yeetornghoo/SocialMovementSentiment/wiki/%23BlackLivesMetter-Tweets-(Batch-2))