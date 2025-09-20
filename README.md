# 🚀 LogoAI Backend

A powerful Node.js backend API for AI-powered logo generation and enhancement using Gemini AI and Groq.

## ✨ Features

- **AI Logo Generation**: Create logos from text descriptions using Gemini AI
- **Logo Enhancement**: Improve existing logos with AI-powered enhancements
- **Prompt Enhancement**: Automatically improve user prompts for better results
- **Fallback System**: Graceful fallback when AI services are unavailable
- **File Upload**: Support for logo reference uploads
- **Health Monitoring**: Built-in health check endpoints

## 🛠️ Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **AI Services**: Google Gemini AI, Groq
- **File Handling**: Multer
- **HTTP Client**: Axios
- **Development**: Nodemon

## 🚀 Quick Start

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- Gemini API Key
- Groq API Key (optional)

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd logoai_backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp env.example .env
   ```
   
   Edit `.env` and add your API keys:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   GROQ_API_KEY=your_groq_api_key_here
   FRONTEND_URL=http://localhost:5173
   PORT=3001
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```

The server will start on `http://localhost:3001`

## 📚 API Endpoints

### Health Check
```
GET /api/health
```
Returns server status and timestamp.

### Logo Generation
```
POST /api/logo/generate
Content-Type: application/json

{
  "description": "modern tech company logo",
  "style": "minimalist",
  "colors": "blue, white"
}
```

### Logo Enhancement
```
POST /api/logo/enhance
Content-Type: multipart/form-data

- file: logo image file
- description: enhancement description
```

### AI Prompt Enhancement
```
POST /api/ai/enhance-prompt
Content-Type: application/json

{
  "prompt": "simple logo",
  "context": {
    "style": "modern",
    "colors": "blue, white",
    "businessType": "technology"
  }
}
```

## 🏗️ Project Structure

```
src/
├── controllers/     # Request handlers
│   ├── aiController.js
│   └── logoController.js
├── routes/         # API routes
│   ├── aiRoutes.js
│   └── logoRoutes.js
├── services/       # Business logic
│   ├── aiService.js
│   ├── geminiService.js
│   └── logoService.js
├── middleware/     # Custom middleware
└── server.js       # Main server file
```

## 🔧 Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PORT` | Server port | 3001 |
| `GEMINI_API_KEY` | Google Gemini API key | Required |
| `GROQ_API_KEY` | Groq API key | Optional |
| `FRONTEND_URL` | Frontend URL for CORS | http://localhost:5173 |

### Docker Support

Build and run with Docker:

```bash
docker build -t logoai-backend .
docker run -p 3001:3001 --env-file .env logoai-backend
```

## 🧪 Development

### Available Scripts

- `npm start` - Start production server
- `npm run dev` - Start development server with hot reload
- `npm test` - Run tests (when implemented)

### Adding New Features

1. Create service in `src/services/`
2. Add controller in `src/controllers/`
3. Define routes in `src/routes/`
4. Register routes in `server.js`

## 🚀 Deployment

### Railway
1. Connect your repository to Railway
2. Set environment variables in Railway dashboard
3. Deploy automatically on push

### Other Platforms
The app is containerized and can be deployed on any platform supporting Docker or Node.js.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For support and questions:
- Create an issue in the repository
- Check the API documentation
- Review the health check endpoint

---

**Built with ❤️ for AI-powered logo creation**
