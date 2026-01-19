# 🎵 Spotify Listening History Analysis

A comprehensive data analysis project that visualizes and analyzes Spotify listening patterns, trends, and personal music preferences over time.

## 📊 Overview

This project analyzes Spotify streaming history data to uncover insights about listening habits, favorite artists, albums, and temporal patterns spanning from **July 2013 to December 2024** (over 11 years of data).

## 🎯 Key Features

- **Comprehensive Statistics**: Total listening hours, unique artists, tracks, and albums
- **Top Artists Analysis**: Identifies most-played artists by both hours and play counts
- **Album Insights**: Deep dive into favorite albums and their listening patterns
- **Temporal Analysis**: Listening trends by year, month, day of week, and hour
- **Beautiful Visualizations**: Professional charts and graphs using matplotlib and seaborn

## 📈 Key Statistics

- **Total Listening Time**: 5,341+ hours
- **Total Plays**: 149,860+ tracks
- **Unique Artists**: 4,113
- **Unique Tracks**: 13,839
- **Unique Albums**: 7,948
- **Data Range**: 4,178 days (2013-07-08 to 2024-12-15)

## 🎸 Top Artists

1. **The Beatles** - 336.2h (13,621 plays)
2. **The Killers** - 294.3h (6,878 plays)
3. **John Mayer** - 201.4h (4,855 plays)
4. **Bob Dylan** - 158.2h (3,814 plays)
5. **Paul McCartney** - 99.3h (2,697 plays)

## 💿 Top Albums

1. **The New Abnormal** - The Strokes (51.9h)
2. **The Beatles** - The Beatles (51.9h)
3. **Imploding The Mirage** - The Killers (44.4h)
4. **Abbey Road** - The Beatles (41.3h)
5. **Blood On The Tracks** - Bob Dylan (41.1h)

## 🛠️ Technologies Used

- **Python 3.x**
- **pandas** - Data manipulation and analysis
- **matplotlib** - Data visualization
- **seaborn** - Statistical data visualization
- **numpy** - Numerical computing
- **Jupyter Notebook** - Interactive development environment

## 📁 Project Structure

```
Spotify/
├── Spotify.ipynb           # Main analysis notebook
├── spotify_history.csv     # Spotify streaming data
└── README.md              # This file
```

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas matplotlib seaborn numpy jupyter
```

### Usage

1. Clone the repository
2. Ensure your Spotify data is in the correct format
3. Open `Spotify.ipynb` in Jupyter Notebook
4. Run all cells to generate the analysis

### Data Format

The analysis expects a CSV file with the following columns:
- `spotify_track_uri`: Track identifier
- `ts`: Timestamp
- `platform`: Platform used
- `ms_played`: Milliseconds played
- `track_name`: Song title
- `artist_name`: Artist name
- `album_name`: Album title
- `reason_start`: Playback start reason
- `reason_end`: Playback end reason
- `shuffle`: Shuffle status
- `skipped`: Skip status

## 📊 Analysis Sections

### 1. Setup & Data Loading
- Import libraries
- Load and prepare the dataset
- Generate derived features (year, month, day, hour)

### 2. Overall Statistics
- Calculate comprehensive listening metrics
- Display summary statistics

### 3. Top Artists Analysis
- Rank artists by listening time and play count
- Visualize top performers with horizontal bar charts

### 4. Top Albums Analysis
- Identify most-played albums
- Cross-reference with artist data

### 5. Temporal Patterns
- Analyze listening habits by time of day, day of week, and year
- Identify peak listening periods

## 🎨 Visualizations

The notebook includes:
- Horizontal bar charts for top artists and albums
- Time series plots for listening trends
- Heatmaps for temporal patterns
- Color-coded visualizations using viridis color scheme

## 📝 Notes

- All timestamps are converted to datetime format for accurate temporal analysis
- Listening time is calculated from milliseconds and converted to hours
- The analysis uses a whitegrid style optimized for data visualization

## 🤝 Contributing

Feel free to fork this project and adapt it for your own Spotify data analysis!

## 📄 License

This project is open source and available for personal use.

## 🙏 Acknowledgments

- Spotify for providing personal data export
- The Python data science community for excellent visualization libraries

---

**Last Updated**: January 2026  
**Data Coverage**: July 2013 - December 2024
