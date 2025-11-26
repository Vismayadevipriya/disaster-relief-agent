# Disaster Relief Information Agent 🌍

An AI-powered multi-agent system designed to help people find shelters and essential support during disasters, using the OpenShelter worldwide dataset and custom geolocation tools.

## 🚀 Project Overview

**Purpose:**  
During emergencies — natural disasters, floods, earthquakes, refugee crises — timely access to information about shelters and support centers can save lives.  
This project builds an AI Agent system that:  
- Understands natural-language questions (via LLM)  
- Finds nearby shelters based on geographic coordinates  
- Supports future expansion (medical facilities, alerts, live availability)

**Core Features:**  
- Multi-agent architecture: router agent + domain agents (e.g. ShelterAgent)  
- Custom geosearch tool (distance-based filtering)  
- Session & memory support for user preferences  
- Observability (logging & tracing)  
- Context engineering & memory bank for long-term user data  
- Demo evaluation suite with sample queries

## 📁 Repository Structure

```
disaster-relief-agent/
│  Disaster_Relief_Agent_Full_Notebook.ipynb   # Main Kaggle/Colab notebook  
│  README.md                                   # This file  
│  
├─ tools/        # Custom tool scripts (e.g. geosearch, utils)  
├─ models/       # (Optional) Pre-trained model weights or saved state  
├─ demo/         # Screenshots, GIFs, example queries for submission  
└─ notebooks/    # (Optional) Additional exploratory notebooks or tests  
```

## 📥 Getting Started

1. Clone the repo:  
   ```bash  
   git clone https://github.com/Vismayadevipriya/disaster-relief-agent.git  
   cd disaster-relief-agent  
   ```

2. (Optional) If using a virtual environment:  
   ```bash  
   python3 -m venv venv  
   source venv/bin/activate  
   ```

3. Install dependencies (example):  
   ```bash  
   pip install pandas geopandas shapely openai  # plus any ADK SDK dependencies  
   ```

4. Open `Disaster_Relief_Agent_Full_Notebook.ipynb` in Kaggle or Colab.  
   - Set the path to the OpenShelter dataset accordingly  
   - Insert your LLM API key (if required)  
   - Run the cells step-by-step

## 📊 Demonstration & Evaluation

- A sample query run is included in the notebook (e.g. “Where is the nearest shelter?” with coordinates for Los Angeles).  
- Logging/tracing is enabled for observability.  
- You can further test using different lat/lon + radius inputs.  

## 🧠 ADK Concepts Demonstrated

| Concept                       | Implementation Notes |
|------------------------------|----------------------|
| Multi-agent system           | RouterAgent + ShelterAgent (+ placeholders for medical/alert agents) |
| Tools                        | Custom `GeoSearchTool`, plus a code-execution tool example |
| Sessions & Memory            | In-memory session service + simple memory bank for user preferences |
| Context engineering          | Context compaction helper for long conversations |
| Observability                | Logging & tracing of tool calls, agent routing, and evaluations |
| Agent evaluation framework   | Simple evaluation harness for sample queries |

## 📄 Submission Files & Links (add before final submission)

- GitHub repository: https://github.com/Vismayadevipriya/disaster-relief-agent  
- Kaggle Notebook: `Disaster_Relief_Agent_Full_Notebook.ipynb`  
- (Optional) Demo GIF / Screencast in `demo/` folder  
- (Optional) Custom tools or models in `tools/`, `models/`

## 💡 Next Steps & Enhancements

- Integrate a geocoding API to accept city/address input (not just lat/lon)  
- Add real-time disaster alert dataset (e.g. GDACS) for AlertAgent  
- Add a medical-facilities dataset and flesh out MedicalAgent  
- Replace simple in-memory storage with persistent database for long-term memory  
- Deploy as a web service (e.g. FastAPI + Docker + Cloud) for real-world use

## ✨ Credits & License

Feel free to reuse or adapt this project. Please give credit if you build upon this code.

---

*This project was developed as part of the Agents Intensive Capstone Project.*