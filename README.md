# 🔗 MERN URL Shortener

A full-stack URL Shortener application built using the **MERN Stack** that converts long URLs into short, shareable links. It also tracks link clicks and generates QR codes for easy sharing.

## 🚀 Live Demo

[Click here to visit the URL Shortener](https://frontend-xks0.onrender.com/)

## 📌 Features

- **URL Shortening:** Converts long URLs into short, unique links.
- **Unique Short IDs:** Generates 7-character short IDs using Nano ID.
- **URL Redirection:** Redirects users to the original URL when they visit a short link.
- **Click Tracking:** Tracks the number of times a short URL is accessed.
- **QR Code Generation:** Automatically generates a QR code for every shortened URL.
- **Download QR Code:** Allows users to download the generated QR code.
- **Copy Short URL:** Easily copies the generated short link to the clipboard.
- **URL Validation:** Validates URLs before generating short links.
- **Database Storage:** Stores original URLs, short IDs, and click counts in MongoDB.

## 🛠️ Tech Stack

### Frontend
- React.js
- Vite
- Tailwind CSS
- DaisyUI
- Axios
- React QR Code
- QRCode

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- Nano ID
- CORS
- Dotenv

### Deployment
- Render

## ⚙️ How It Works

1. Enter a long URL into the input field.
2. The frontend sends the URL to the backend through an API request.
3. The backend validates the URL.
4. Nano ID generates a unique 7-character short ID.
5. The original URL and short ID are stored in MongoDB.
6. The application returns the generated short URL.
7. A QR code is generated for the shortened URL.
8. When someone opens the short URL, the backend retrieves the original URL and redirects the user.
9. The click count is incremented whenever the short URL is accessed.

## 📂 Project Structure

```text
mern-url-shortner/
│
├── backend/
│   ├── models/
│   │   └── Url.js
│   ├── routes/
│   │   └── url.js
│   ├── server.js
│   ├── package.json
│   └── .env
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── public/
│   ├── package.json
│   └── .env
│
└── README.md
```

*Note: Update the folder structure if your actual project uses different filenames or directories.*

## 💻 Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Jayachaithanyaram/mern-url-shortner.git
```

### 2. Navigate to the Project Directory

```bash
cd mern-url-shortner
```

### 3. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
FRONTEND_URL=http://localhost:5173
BASE_URL=http://localhost:5000
```

Start the backend server:

```bash
npm start
```

### 4. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
```

Create a `.env` file inside the frontend folder:

```env
VITE_BACKEND_URL=http://localhost:5000
```

Start the frontend development server:

```bash
npm run dev
```

Open the local development URL displayed in your terminal, usually:

```text
http://localhost:5173
```

## 🔐 Environment Variables

| Variable | Description |
|---|---|
| `PORT` | Backend server port |
| `MONGO_URI` | MongoDB connection string |
| `FRONTEND_URL` | Frontend URL allowed by CORS |
| `BASE_URL` | Backend base URL used to generate short links |
| `VITE_BACKEND_URL` | Backend API URL used by the frontend |

**Important:** Never upload your actual `.env` files or MongoDB credentials to GitHub.

## 📡 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/shorten` | Generates a shortened URL |
| GET | `/:shortId` | Redirects to the original URL and updates click count |

### Example: Shorten URL

**Request:**

```http
POST /shorten
```

**Request Body:**

```json
{
  "originalUrl": "https://www.example.com"
}
```

**Example Response:**

```json
{
  "shortId": "Ab12Cd3",
  "shortUrl": "http://localhost:5000/Ab12Cd3"
}
```

## 🌱 Future Enhancements

- User authentication and authorization.
- Dashboard to manage shortened URLs.
- Detailed URL analytics.
- Custom short URL aliases.
- URL expiration functionality.
- QR code customization.

## 👨‍💻 Author

**Jaya Chaithanya Ram**

- GitHub: [@Jayachaithanyaram](https://github.com/Jayachaithanyaram)

---

⭐ If you find this project useful, consider giving it a star on GitHub!

**Built with ❤️ using the MERN Stack.**
