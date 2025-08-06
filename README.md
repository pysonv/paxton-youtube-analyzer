# 🎥 PAXTON YouTube Analyzer

A real-time YouTube video analytics dashboard built with Python Flask, featuring comprehensive analytics, beautiful charts, and live data visualization.

![PAXTON YouTube Analyzer](https://img.shields.io/badge/PAXTON-YouTube%20Analyzer-blue?style=for-the-badge&logo=youtube)
![Python](https://img.shields.io/badge/Python-3.8+-green?style=for-the-badge&logo=python)
![Flask](https://img.shields.io/badge/Flask-2.3+-red?style=for-the-badge&logo=flask)
![Real-time](https://img.shields.io/badge/Real--time-Socket.IO-orange?style=for-the-badge&logo=socket.io)

## ✨ Features

- 🔍 **Real-time Video Analysis** - Analyze any YouTube video with detailed statistics
- 📊 **Interactive Charts** - Beautiful line charts and doughnut charts for data visualization
- 📈 **Live Analytics Dashboard** - Real-time updates of views, likes, comments, and engagement rates
- 🎯 **Trending Videos** - Discover and analyze trending videos from around the world
- 📱 **Responsive Design** - Works perfectly on desktop, tablet, and mobile devices
- ⚡ **Real-time Updates** - Live data streaming with Socket.IO
- 🎨 **Modern UI/UX** - Beautiful gradient design with smooth animations
- 🔄 **Auto-refresh** - Automatic updates of trending videos and analytics

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- YouTube Data API v3 key

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/paxton-youtube-analyzer.git
   cd paxton-youtube-analyzer
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   ```bash
   # Create a .env file
   echo "YOUTUBE_API_KEY=your_youtube_api_key_here" > .env
   ```

4. **Get YouTube API Key**
   - Go to [Google Cloud Console](https://console.cloud.google.com/)
   - Create a new project or select existing one
   - Enable YouTube Data API v3
   - Create credentials (API Key)
   - Add the API key to your `.env` file

5. **Run the application**
   ```bash
   python app.py
   ```

6. **Open your browser**
   - Navigate to `http://localhost:5000`
   - Start analyzing YouTube videos!

## 🛠️ Usage

### Analyzing Videos

1. **Enter YouTube URL or Video ID** in the search bar
   - Full URL: `https://www.youtube.com/watch?v=dQw4w9WgXcQ`
   - Video ID: `dQw4w9WgXcQ`
   - Short URL: `https://youtu.be/dQw4w9WgXcQ`

2. **Click "Analyze"** to get comprehensive analytics

3. **View Results** including:
   - View count, likes, comments
   - Engagement rate calculation
   - Video metadata (title, channel, duration)
   - Real-time performance trends

### Dashboard Features

- **Overview Cards**: Real-time metrics for views, likes, comments, and engagement rate
- **Performance Trends**: Interactive line chart showing data over time
- **Engagement Distribution**: Doughnut chart showing engagement breakdown
- **Trending Videos**: Current trending videos with refresh capability
- **Real-time Activity Feed**: Live updates of system activities

## 📁 Project Structure

```
paxton-youtube-analyzer/
├── app.py                 # Main Flask application
├── requirements.txt       # Python dependencies
├── .env                  # Environment variables (create this)
├── README.md             # This file
├── templates/
│   └── index.html        # Main dashboard template
└── static/
    ├── styles.css        # CSS styles
    └── app.js           # Frontend JavaScript
```

## 🔧 API Endpoints

- `GET /` - Main dashboard
- `GET /api/analytics` - Get current analytics data
- `GET /api/video/<video_id>` - Get video analytics
- `GET /api/channel/<channel_id>` - Get channel analytics
- `GET /api/trending` - Get trending videos
- `POST /api/analyze` - Analyze video or channel

## 🌐 Deployment

### Heroku Deployment

1. **Create Heroku app**
   ```bash
   heroku create your-app-name
   ```

2. **Set environment variables**
   ```bash
   heroku config:set YOUTUBE_API_KEY=your_api_key
   ```

3. **Deploy**
   ```bash
   git push heroku main
   ```

### Docker Deployment

1. **Build Docker image**
   ```bash
   docker build -t paxton-youtube-analyzer .
   ```

2. **Run container**
   ```bash
   docker run -p 5000:5000 -e YOUTUBE_API_KEY=your_api_key paxton-youtube-analyzer
   ```

### Local Development

```bash
# Install development dependencies
pip install -r requirements.txt

# Run with auto-reload
python app.py
```

## 🎨 Customization

### Styling
- Modify `static/styles.css` to customize the appearance
- Update color schemes, fonts, and layout

### Features
- Add new analytics metrics in `app.py`
- Extend chart functionality in `static/app.js`
- Add new API endpoints for additional data

## 🔒 Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `YOUTUBE_API_KEY` | YouTube Data API v3 key | Yes |
| `PORT` | Server port (default: 5000) | No |
| `SECRET_KEY` | Flask secret key | No |

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [YouTube Data API v3](https://developers.google.com/youtube/v3) for video data
- [Chart.js](https://www.chartjs.org/) for beautiful charts
- [Socket.IO](https://socket.io/) for real-time communication
- [Font Awesome](https://fontawesome.com/) for icons

## 📞 Support

If you have any questions or need help:

- Create an [issue](https://github.com/yourusername/paxton-youtube-analyzer/issues)
- Contact: your-email@example.com

## 🚀 Live Demo

Check out the live demo: [https://paxton-youtube-analyzer.herokuapp.com](https://paxton-youtube-analyzer.herokuapp.com)

---

**Made with ❤️ by PAXTON Team**
# YOUTUBE-VIDEO-ANALYSIS
