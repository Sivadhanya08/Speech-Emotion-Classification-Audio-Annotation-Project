Speech Emotion Classification – Dataset Annotation Project

This project demonstrates a complete workflow for building an Emotion Classification Dataset from audio speech files using Label Studio.
The goal is to prepare high-quality labeled data for future Machine Learning models that can classify emotions from speech.

You created a structured annotation pipeline where each audio file is labeled with one of the following emotions:

* Neutral
* Calm
* Happy
* Sad
* Angry
* Fearful
* Disgust
* Surprised

This project showcases your practical skills in data annotation, dataset preparation, and audio-based ML pipelines.

Tools and Technologies

| Category                  | Tools                                                       |
| ------------------------- | ----------------------------------------------------------- |
| Annotation Tool           | Label Studio                                                |
| Dataset Source            | RAVDESS (Ryerson Audio-Visual Database of Emotional Speech) |
| Audio Format              | WAV                                                         |
| Programming / Utility     | JSON for dataset output                                     |
| Operating System          | Windows                                                     |

Workflow

Audio Upload

* Imported 1,440+ RAVDESS audio files into Label Studio.
* Ensured that each file was recognized and playable inside the labeling panel.

Labeling Setup

Configured the annotation interface using the following XML configuration:

xml
<View>
  <Audio name="audio" value="$audio" />
  <Choices name="emotion" toName="audio" choice="single" required="true">
    <Choice value="neutral" />
    <Choice value="calm" />
    <Choice value="happy" />
    <Choice value="sad" />
    <Choice value="angry" />
    <Choice value="fearful" />
    <Choice value="disgust" />
    <Choice value="surprised" />
  </Choices>
</View>

This allowed easy labeling of every audio clip with a single emotion.

Manual Annotation

* Labeled each speech audio using the Label Studio interface
* Used the play/pause option to listen and mark the correct emotion
* Completed **all 1,440 audio annotations** successfully
* Each annotation was stored in Label Studio as a JSON object

 Exporting Labeled Dataset

The entire project was exported as a Label Studio JSON file, containing fields like:

json
{
  "data": {
    "audio": "03-01-01-01-01-01-01.wav"
  },
  "annotations": [
    {
      "result": [
        {
          "type": "choices",
          "from_name": "emotion",
          "to_name": "audio",
          "value": { "choices": ["neutral"] }
        }
      ]
    }
  ]
}

This JSON dataset is machine learning ready

Folder Structure

SpeechEmotionClassification/
│
├── audio/
│   ├── 03-01-01-01-01-01-01.wav
│   ├── 03-01-01-01-01-02-01.wav
│   └── ...
│
├── annotations/
│   └── speech_emotion_labels.json     # Full exported JSON file
│
└── README.md

Example JSON Output
json
{
  "id": 62,
  "data": {
    "audio": "03-01-01-01-01-01-01.wav"
  },
  "annotations": [
    {
      "id": 53,
      "result": [
        {
          "type": "choices",
          "from_name": "emotion",
          "to_name": "audio",
          "value": {
            "choices": ["neutral"]
          }
        }
      ]
    }
  ]
}

Key Learnings

* Learned how to set up and configure a professional annotation pipeline
* Understood audio annotation workflows and UX
* Successfully labeled over **1,400 audio clips**
* Gained experience in **Label Studio**, JSON formatting, and dataset preparation
* Built a real-world dataset useful for ML models such as:

  * Emotion Recognition
  * Speech Therapy Analysis
  * Call Center Sentiment Detection

Future Enhancements

* Train a deep learning model (CNN, RNN, LSTM) for speech emotion recognition
* Extract MFCC and spectrogram features from audio files
* Build a live speech emotion detection demo
* Deploy as a web application with real-time emotion detection

Tags

`SpeechEmotionRecognition` `AudioAnalysis` `DataAnnotation`
`LabelStudio` `MachineLearning` `DeepLearning` `RAVDESS`
`Python` `DatasetPreparation`

License

This project is open-source under the MIT License.
Feel free to use, modify, or extend it for research or educational purposes.

Author
Sivadhanya S
Computer Science and Engineering Student

📧 Email: sivadhanya5757@gmail.com
🔗 LinkedIn: www.linkedin.com/in/sivadhanya-s-432a7425a
🐙 GitHub: https://github.com/Sivadhanya08/Speech-Emotion-Classification-Audio-Annotation-Project
