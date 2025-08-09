# User List App

A modern, responsive React application that displays user information fetched from the JSONPlaceholder API. Built with React 19 and modern JavaScript practices.

## 🚀 Features

- **Responsive Design**: Mobile-first responsive layout using CSS Grid
- **Real-time Data**: Fetches live user data from JSONPlaceholder API
- **Loading States**: Smooth loading indicators while fetching data
- **Error Handling**: Comprehensive error handling with user-friendly messages
- **Modern React**: Uses React 19 with functional components and hooks
- **Clean UI**: Modern card-based design with consistent styling

## 🛠️ Tech Stack

- **Frontend**: React 19.1.1
- **HTTP Client**: Axios
- **Styling**: CSS3 with responsive design
- **Build Tool**: Create React App
- **Testing**: React Testing Library

## 📋 Prerequisites

- Node.js (version 16 or higher)
- npm or yarn package manager

## 🚦 Quick Start

### Installation

```bash
# Clone the repository
git clone [your-repo-url]
cd user-list-app

# Install dependencies
npm install

# Start the development server
npm start
```

The application will open at [http://localhost:3000](http://localhost:3000).

### Build for Production

```bash
# Build the app for production
npm run build

# Serve the production build
npm install -g serve
serve -s build
```

## 📁 Project Structure

```
user-list-app/
├── public/
│   ├── index.html
│   └── favicon.ico
├── src/
│   ├── components/
│   │   └── UserList.js
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── index.css
├── package.json
└── README.md
```

## 🔧 API Integration

The app fetches user data from the JSONPlaceholder API:

- **Endpoint**: `https://jsonplaceholder.typicode.com/users`
- **Method**: GET
- **Response**: Array of user objects with detailed information

### User Data Structure

```json
{
  "id": 1,
  "name": "Leanne Graham",
  "username": "Bret",
  "email": "Sincere@april.biz",
  "phone": "1-770-736-8031 x56442",
  "website": "hildegard.org",
  "address": {
    "street": "Kulas Light",
    "city": "Gwenborough",
    "zipcode": "92998-3874"
  }
}
```

## 🎨 Styling

- **Color Scheme**: Modern blue-gray palette
- **Typography**: Clean sans-serif fonts
- **Layout**: CSS Grid for responsive card layout
- **Responsive**: Mobile-first design approach

## 🧪 Testing

```bash
# Run tests
npm test

# Run tests in watch mode
npm test -- --watch

# Generate coverage report
npm test -- --coverage
```

## 🚀 Deployment Options

### Vercel

```bash
npm install -g vercel
vercel
```

### Netlify

1. Build the project: `npm run build`
2. Drag and drop the `build` folder to Netlify

### GitHub Pages

```bash
npm install --save-dev gh-pages
# Add homepage to package.json
npm run deploy
```

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [JSONPlaceholder](https://jsonplaceholder.typicode.com/) for providing the test API
- [React](https://reactjs.org/) for the amazing framework
- [Create React App](https://create-react-app.dev/) for the build setup
