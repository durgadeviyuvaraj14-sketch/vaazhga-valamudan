Vaazhga Valamudan – AI Fitness & Health Tutor

Vaazhga Valamudan (வாழ்க வளமுடன்) is an AI-powered fitness and wellness tutor designed to provide personalized fitness guidance, nutrition insights, activity tracking, and lifestyle recommendations.

The application supports Tamil, English, and Tanglish conversations to make fitness guidance more accessible.

Features

Personalized Profile:
-Enter age, height, weight, fitness goal, dietary preference, and daily routine.
- BMI & Fitness Insights: View estimated BMI, calorie requirements, and protein guidance.
- AI Fitness Tutor: Get conversational fitness and nutrition guidance using the Groq API.
- Tamil & English Support:Interact in Tamil, English, or Tanglish.
- Activity Tracking: Record daily steps manually.
- Google Fit Integration:Includes an experimental Google Fit connection.
- Progress Tracking: Maintain daily activity, hydration, and sleep logs.
- Daily Wellness Path: Follow structured steps covering nutrition, activity, recovery, and progress reviews.

 Technology Stack

- HTML5
- CSS3
- JavaScript
- Groq API
- Browser Local Storage
- Google Identity Services (experimental Google Fit integration)

## Project Structure

```text
vaazhga-valamudan/
├── fitness-tutor.html
├── icon.svg
└── README.md
```

 Getting Started

1. Clone or download this repository.
2. Open `fitness-tutor.html` in Google Chrome or Microsoft Edge.
3. Open the Settings section.
4. Add your own Groq API key.
5. Select the available AI model and save your settings.
6. Complete your fitness profile and start exploring the application.

An internet connection is required for AI-powered features.

Privacy & Security Considerations

- The application does not contain a built-in API key. Users provide their own Groq API key.
- The API key and application data are stored in browser `localStorage`.
- API keys stored in `localStorage` are not encrypted and should not be treated as secure storage.
- Profile information and conversation context are sent to Groq when using the AI tutor.
- Users should avoid entering sensitive personal or medical information.
- The application currently has no backend authentication system.

Health & Safety Disclaimer

This application is an educational wellness prototype and is not a substitute for professional medical advice, diagnosis, or treatment.

BMI, calorie, and protein values are estimates and may not be appropriate for every individual. The current calculations require further validation, particularly for users under 18 and people with specific health conditions.

Consult a qualified healthcare professional before making significant changes to diet, exercise, or health routines.

Project Status

**Under Development**

Vaazhga Valamudan is an evolving prototype. Features, calculations, integrations, and security measures are subject to improvement.

## Author

Developed as a personal AI and software development project.
