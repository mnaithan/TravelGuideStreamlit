# ✈️ Travel Guide Generator

A Streamlit web application that generates personalized travel itineraries using OpenAI's GPT-4 and LangChain. Simply input your destination city, preferred month, and budget level to get a comprehensive travel guide!

## 🌟 Features

- **Interactive UI**: Clean and intuitive Streamlit interface
- **AI-Powered**: Uses OpenAI's GPT-4o-mini model for intelligent travel recommendations
- **Personalized**: Customized itineraries based on city, month, and budget
- **Comprehensive**: Includes attractions, cuisine, local phrases, and budget tips
- **Real-time**: Instant generation of travel guides
- **PDF Export**: Download your travel guide as a beautifully formatted PDF

## 📋 What You Get

For each travel guide, you'll receive:

1. **Must-visit attractions** - Key landmarks and activities
2. **Local cuisine recommendations** - Traditional dishes to try
3. **Useful phrases** - Essential phrases in the local language
4. **Budget-specific tips** - Money-saving advice tailored to your budget level
5. **PDF Download** - Beautifully formatted PDF for offline reading

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- OpenAI API key ([Get one here](https://platform.openai.com/api-keys))

### Installation

1. **Clone or download** this repository
2. **Navigate** to the TravelGuide folder:
   ```bash
   cd TravelGuide
   ```

3. **Create a virtual environment** (recommended):
   ```bash
   python -m venv venv
   ```

4. **Activate the virtual environment**:
   - On Windows:
     ```bash
     venv\Scripts\activate
     ```
   - On macOS/Linux:
     ```bash
     source venv/bin/activate
     ```

5. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

### Running the Application

1. **Set up your API key**:
   - Copy `env_template.txt` to `.env`
   - Edit `.env` and add your OpenAI API key:
     ```
     OPENAI_API_KEY=your-actual-api-key-here
     ```

2. **Start the Streamlit app**:
   ```bash
   streamlit run app.py
   ```

3. **Open your browser** and navigate to the URL shown in the terminal (usually `http://localhost:8501`)

4. **Fill in your travel preferences**:
   - City name
   - Month of travel
   - Budget level (Low/Medium/High)

5. **Click "Generate Travel Guide"** and enjoy your personalized itinerary!

## 🔧 Configuration

### API Key Setup

The app automatically loads your OpenAI API key from a `.env` file. This is the recommended and most secure method:

1. **Copy the template file**:
   ```bash
   copy env_template.txt .env
   ```

2. **Edit the `.env` file** and replace `your-openai-api-key-here` with your actual API key:
   ```
   OPENAI_API_KEY=sk-your-actual-api-key-here
   ```

3. **Restart the app** for changes to take effect

### Alternative: Environment Variables

You can also set the API key as a system environment variable:

```bash
export OPENAI_API_KEY="your-api-key-here"
```

## 📁 Project Structure

```
TravelGuide/
├── app.py              # Main Streamlit application
├── requirements.txt    # Python dependencies
├── env_template.txt    # Environment variables template
├── setup.bat           # Windows setup script
└── README.md          # This file
```

## 🛠️ Dependencies

- **streamlit**: Web application framework
- **langchain**: Framework for developing LLM applications
- **langchain-openai**: OpenAI integration for LangChain
- **openai**: OpenAI Python client
- **python-dotenv**: Environment variable management
- **reportlab**: PDF generation library
- **weasyprint**: Additional PDF formatting support

## 💡 Usage Tips

- **Be specific with city names**: Use full city names (e.g., "Paris" instead of "France")
- **Budget levels**: 
  - Low: Budget-friendly options, hostels, street food
  - Medium: Mid-range hotels, mix of restaurants
  - High: Luxury accommodations, fine dining
- **Month selection**: Consider seasonal activities and weather
- **PDF Download**: After generating your guide, click the download button to save a beautifully formatted PDF

## 📄 PDF Export Feature

The app includes a powerful PDF export feature that creates professional travel guides:

- **Beautiful formatting** with custom styling and colors
- **Complete information** including all sections from the web version
- **Trip details** with destination, month, budget, and generation date
- **Professional layout** optimized for printing and offline reading
- **Automatic filename** based on your trip details (e.g., `Travel_Guide_Paris_June_High.pdf`)

## 🔒 Security Notes

- Your API key is stored locally in the `.env` file (not uploaded anywhere)
- The `.env` file is automatically ignored by git to prevent accidental commits
- No data is permanently stored or transmitted to external servers
- Always keep your OpenAI API key secure and never share it publicly

## 🐛 Troubleshooting

### Common Issues

1. **"OpenAI API Key not found!" error**:
   - Make sure you've created a `.env` file with your API key
   - Check that the `.env` file is in the same folder as `app.py`
   - Verify your API key format: `OPENAI_API_KEY=sk-your-actual-key-here`
   - Restart the app after creating/editing the `.env` file

2. **"Error generating travel guide"**:
   - Verify your API key is correct and has sufficient credits
   - Check your internet connection
   - Ensure you have sufficient OpenAI credits

3. **App won't start**:
   - Make sure all dependencies are installed: `pip install -r requirements.txt`
   - Check that you're using Python 3.8 or higher

## 🤝 Contributing

Feel free to submit issues, feature requests, or pull requests to improve this application!

## 📄 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- OpenAI for providing the GPT-4 API
- LangChain for the excellent LLM framework
- Streamlit for the amazing web app framework

---

**Happy Traveling! ✈️🌍**
