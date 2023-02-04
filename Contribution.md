## Introduction
Thank you for your interest in contributing to this project.  
Below is an explanation of our contributions to the language and transcription service, but we also welcome any other contributions.  
However, I'm always busy, so I can't immediately reflect what you have contributed to the release.  
Therefore, please wait for a few months for the contributions to be reflected.  
**\*The rules for contributing to this project follow the contents of the [Open Source Guides](https://opensource.guide/).**
## Contribution to translation
Currently, the languages ​​available for this application are:  
[English](https://github.com/bigbamboo-jp/cloud-ocr-snip/blob/main/Cloud%20OCR%20Snip/Cloud%20OCR%20Snip/Languages/en-US.xaml), [Japanese(日本語)](https://github.com/bigbamboo-jp/cloud-ocr-snip/blob/main/Cloud%20OCR%20Snip/Cloud%20OCR%20Snip/Languages/ja-JP.xaml)  
You may help us improve the translation of the above languages, or you may add support for new languages.  
Please note that this application does not support the ability to read external language data, so any changes to the language will need to be rebuilt.  
Therefore, the new language data created will be incorporated in the next release.  
### Contribution method
Add the created language file to the [Languages folder](https://github.com/bigbamboo-jp/cloud-ocr-snip/tree/main/Cloud%20OCR%20Snip/Cloud%20OCR%20Snip/Languages).  
Then write information about the language to be added to the [language information file](https://github.com/bigbamboo-jp/cloud-ocr-snip/blob/main/Cloud%20OCR%20Snip/Cloud%20OCR%20Snip/Languages/LanguageInformation.xaml).
- If you need a template, use the en-US (English) language file.  
- This application works even if all the text is not included in the language file (missing text will be displayed in English).
## Contribution to transcription service
Currently, the transcription services available in this application are:  
[Google Cloud Vision API](https://github.com/bigbamboo-jp/cloud-ocr-snip/tree/main/Cloud%20OCR%20Snip/Cloud%20OCR%20Snip/TranscriptionServices/Google%20Cloud%20Vision%20API)  
You may help us fix bugs or add features to the transcription service above, or you may add support for a new transcription service.  
Please note that this application does not support the ability to load programs externally, so any changes to the transcription service will need to be rebuilt.  
Therefore, the content that you have contributed will be incorporated in the next release.
### Contribution method
Create a new folder (name should be service name) in the [transcription service folder](https://github.com/bigbamboo-jp/cloud-ocr-snip/tree/main/Cloud%20OCR%20Snip/Cloud%20OCR%20Snip/TranscriptionServices), and create a new class (name should be service name) that inherits the [Service class](https://github.com/bigbamboo-jp/cloud-ocr-snip/blob/main/Cloud%20OCR%20Snip/Cloud%20OCR%20Snip/TranscriptionServices/Service.cs) in it. When you're done, write the transcription service information you want to add to the [Functions class](https://github.com/bigbamboo-jp/cloud-ocr-snip/blob/main/Cloud%20OCR%20Snip/Cloud%20OCR%20Snip/TranscriptionServices/Functions.cs) in the TranscriptionService namespace.
### Prohibitions
For security reasons, it is forbidden for each transcription service's own programs to access programs in the Cloud_OCR_Snip namespace or to read or write application configuration files (including the additional data file).  
Basic functionality is available in the [Functions class](https://github.com/bigbamboo-jp/cloud-ocr-snip/blob/main/Cloud%20OCR%20Snip/Cloud%20OCR%20Snip/TranscriptionServices/Functions.cs) of the TranscriptionService namespace, so please use that (if you need something that is not there, please open an issue).