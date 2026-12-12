DSC 4354 Project 3: Voice Login with Deepfake and Liveness checks  
By: Aiden Bojorquez, Nina Ngeno

Setup Instructions:

1. Upload project3\_final.ipynb to Google Colab.  
2. Restart runtime and run all cells in order.  
3. Enter a temporary password of at least 12 characters when prompted at the last cell.  
4. Open the Gradio URL. (only active under a running colab session)  
5. Enter the username project3 and use the password created in step 3\.  
6. Record two audio samples, sign the consent and click enroll  
7. Next click the login and attack tests tab and click generate a new challenge  
8. Record an audio recording stating the four challenge words to login successfully.

Model Explanations

1.Deepfake Detection Gustking Wav2Vec2

	We used a pretrained Wav2vec2 XLs-R model that is fine tuned to classify audio as AI generated or authentic human. The model takes the voice recordings the user supplies and resamples it to 16 kHz. It then utilizes convolutional layers to extract specific acoustic features by learning the difference between natural and synthetic speech. Additionally it uses transformer layers to learn speech context. As a result a classification layer produces scores for real and ai generated audio.  
Model: [https\://huggingface.co/Gustking/wav2vec2-large-xlsr-deepfake-audio-classification](https://huggingface.co/Gustking/wav2vec2-large-xlsr-deepfake-audio-classification)

2\. Speaker Verification SpeechBrain ECAPA-TDNN

	We used a pretrained model from SpeechBrain called ECAPA-TDNN to verify the identity of a speaker. This model was trained on VoxCeleb speaker data and converts voice recordings into 192 embeddings representing speaker characteristics. In our project two audio recordings are combined to create a speaker profile. The model determines if the audio is a match by calculating cosine simularity between the two and a score of greater than 0.50 earns a pass.  
Model: [https\://huggingface.co/speechbrain/spkrec-ecapa-voxceleb](https://huggingface.co/speechbrain/spkrec-ecapa-voxceleb)

3\. Liveness Verification OpenAI Whisper

	We used OpenAI Whisper to transcribe voice recordings. During the test the app randomly generates four words that the user must repeat within 3 minutes. Next whisper transcribes the recording and determines if the phrase matches the generated key words. If it is a match the login is accepted otherwise it is rejected. This restricts the login to live audio so it guarantees the challenge phrase is correct. However, it does not restrict AI recordings from passing the test.  
Model: [https\://huggingface.co/openai/whisper-tiny.en](https://huggingface.co/openai/whisper-tiny.en)

## **AI Usage**

We used ChatGPT to assist with model integration, web interface development, and troubleshooting. We executed the application and collected the actual test results.