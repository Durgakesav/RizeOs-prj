# RizeOS Job Portal - Professional Networking & Job Platform

A comprehensive, enterprise-level job portal and professional networking platform inspired by LinkedIn, Upwork, and AngelList, enhanced with AI-powered features, Web3 wallet integration, and blockchain payment systems.

## 🚀 Features

### Core Platform
- **Professional Networking**: Follow/unfollow system, skill endorsements, recommendations
- **Job Management**: Comprehensive job posting, application, and matching system
- **Social Feed**: Professional content sharing with engagement features
- **Real-time Messaging**: Advanced messaging system with file sharing
- **Analytics Dashboard**: Comprehensive user and platform analytics
- **Notification System**: Multi-channel smart notifications

### AI-Powered Features
- **Skill Extraction**: NLP-based skill extraction from resumes and bios
- **Job Matching**: Intelligent job-candidate matching algorithms
- **Smart Recommendations**: Personalized content and connection suggestions
- **Analytics Insights**: AI-powered analytics and trend analysis

### Web3 & Blockchain
- **Wallet Integration**: MetaMask/Phantom wallet connection
- **Blockchain Payments**: Ethereum-based platform fee system
- **Smart Contracts**: Automated payment verification and escrow
- **Decentralized Identity**: Web3-based user identity management

### Premium Features
- **Advanced Search**: Premium search filters and saved searches
- **Enhanced Analytics**: Comprehensive analytics and custom reports
- **Priority Support**: Dedicated customer support and account management
- **Custom Branding**: White-label and custom branding options

## 🛠 Tech Stack

### Backend
- **Node.js** with Express.js framework
- **MongoDB** with Mongoose ODM
- **JWT** authentication with bcrypt password hashing
- **Ethers.js** for Ethereum blockchain integration
- **Natural** and **Compromise** for NLP/AI features
- **Socket.io** for real-time messaging (planned)

### Frontend (Planned)
- **React.js** with TypeScript
- **Tailwind CSS** for styling
- **Redux Toolkit** for state management
- **React Router** for navigation
- **Axios** for API communication
- **Web3.js** for blockchain integration

### Infrastructure
- **MongoDB Atlas** for database hosting
- **JWT** for stateless authentication
- **Helmet** for security headers
- **CORS** for cross-origin requests
- **Rate Limiting** for API protection

## 📁 Project Structure

```
RizeOS-FullStackProject/
├── server/
│   ├── models/
│   │   ├── User.js              # User profiles and networking
│   │   ├── Job.js               # Job postings and applications
│   │   ├── Payment.js           # Blockchain payment tracking
│   │   ├── Post.js              # Social feed posts
│   │   ├── Message.js           # Messaging system
│   │   ├── Conversation.js      # Conversation management
│   │   └── Notification.js      # Notification system
│   ├── routes/
│   │   ├── auth.js              # Authentication endpoints
│   │   ├── users.js             # User management and networking
│   │   ├── jobs.js              # Job posting and applications
│   │   ├── payments.js          # Blockchain payment handling
│   │   ├── ai.js                # AI-powered features
│   │   ├── posts.js             # Social feed management
│   │   ├── messages.js          # Messaging system
│   │   ├── analytics.js         # Analytics and insights
│   │   └── notifications.js     # Notification management
│   ├── middleware/
│   │   └── auth.js              # JWT authentication middleware
│   ├── index.js                 # Main server file
│   ├── package.json             # Backend dependencies
│   └── env.example              # Environment variables template
├── client/                      # React frontend (planned)
├── package.json                 # Root package.json
├── README.md                    # This file
├── MODELS_DOCUMENTATION.md      # Database models documentation
├── ROUTES_DOCUMENTATION.md      # API endpoints documentation
└── FUNCTIONALITIES_DOCUMENTATION.md # Features overview
```

## 🚀 Quick Start

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (local or Atlas)
- MetaMask or Phantom wallet
- Ethereum testnet (Goerli, Sepolia)

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd RizeOS-FullStackProject
```

2. **Install dependencies**
```bash
npm run install-all
```

3. **Set up environment variables**
```bash
cd server
cp env.example .env
# Edit .env with your configuration
```

4. **Start the backend server**
```bash
cd server
npm run dev
```

5. **Access the API**
- Backend: `http://localhost:5001`
- API Health Check: `http://localhost:5001/api/health`

## 🔧 Environment Setup

Create a `.env` file in the `server` directory:

```env
# Server Configuration
PORT=5001
NODE_ENV=development

# Database
MONGODB_URI=mongodb://localhost:27017/rizeos-job-portal

# JWT Authentication
JWT_SECRET=your-super-secret-jwt-key

# Client URL (for CORS)
CLIENT_URL=http://localhost:3000

# Blockchain Configuration
ETHEREUM_RPC_URL=https://goerli.infura.io/v3/YOUR_INFURA_KEY
ADMIN_WALLET_ADDRESS=0x742d35Cc6634C0532925a3b8D4C9db96C4b4d8b6
```

## 📚 API Documentation

### Authentication Endpoints
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user profile
- `PUT /api/auth/profile` - Update user profile
- `PUT /api/auth/change-password` - Change password

### User Management
- `GET /api/users/:userId` - Get user profile
- `POST /api/users/:userId/follow` - Follow user
- `DELETE /api/users/:userId/follow` - Unfollow user
- `GET /api/users/:userId/followers` - Get followers
- `GET /api/users/:userId/following` - Get following
- `POST /api/users/:userId/endorse` - Endorse skill
- `POST /api/users/:userId/recommend` - Write recommendation
- `GET /api/users/search` - Search users
- `GET /api/users/suggestions` - Get suggested users

### Job Management
- `GET /api/jobs` - Get job listings
- `GET /api/jobs/:id` - Get specific job
- `POST /api/jobs` - Create job posting
- `POST /api/jobs/:id/apply` - Apply for job
- `PUT /api/jobs/:jobId/applications/:applicationId` - Update application
- `GET /api/jobs/my/jobs` - Get user's posted jobs
- `GET /api/jobs/my/applications` - Get user's applications

### Blockchain Payments
- `GET /api/payments/fee` - Get platform fees
- `POST /api/payments/create` - Create payment intent
- `POST /api/payments/verify` - Verify blockchain transaction
- `GET /api/payments/history` - Get payment history

### AI Features
- `POST /api/ai/extract-skills` - Extract skills from text
- `GET /api/ai/match-jobs` - Get AI-matched jobs
- `GET /api/ai/match-candidates/:jobId` - Get AI-matched candidates

### Social Feed
- `GET /api/posts/feed` - Get social feed
- `POST /api/posts` - Create post
- `GET /api/posts/:id` - Get specific post
- `POST /api/posts/:id/like` - Like/unlike post
- `POST /api/posts/:id/comments` - Add comment
- `GET /api/posts/search` - Search posts

### Messaging System
- `GET /api/messages/conversations` - Get conversations
- `GET /api/messages/conversations/:conversationId/messages` - Get messages
- `POST /api/messages/conversations/:conversationId/messages` - Send message
- `POST /api/messages/conversations` - Start conversation
- `PUT /api/messages/conversations/:conversationId/read` - Mark as read

### Analytics
- `GET /api/analytics/user-dashboard` - User analytics
- `GET /api/analytics/job-performance/:jobId` - Job performance
- `GET /api/analytics/platform` - Platform analytics
- `GET /api/analytics/engagement` - Engagement analytics

### Notifications
- `GET /api/notifications` - Get notifications
- `PUT /api/notifications/:notificationId/read` - Mark as read
- `PUT /api/notifications/read-all` - Mark all as read
- `GET /api/notifications/settings` - Get notification settings
- `PUT /api/notifications/settings` - Update notification settings

## 🔒 Security Features

- **JWT Authentication**: Secure token-based authentication
- **Password Hashing**: Bcrypt with salt rounds
- **Rate Limiting**: API rate limiting to prevent abuse
- **CORS Protection**: Cross-origin resource sharing protection
- **Input Validation**: Comprehensive input validation and sanitization
- **Helmet Security**: Security headers and protection
- **Environment Variables**: Secure configuration management

## 🤖 AI & Machine Learning

### Skill Extraction
- Natural language processing for skill identification
- Context-aware skill recognition
- Skill normalization and categorization
- Continuous learning from user feedback

### Intelligent Matching
- Advanced job-candidate matching algorithms
- Skill-based scoring with weighted analysis
- Experience level matching
- Cultural fit assessment
- Match confidence scoring

### Smart Recommendations
- Personalized content recommendations
- Industry trend analysis
- Career path guidance
- Learning path suggestions
- Network connection recommendations

## ⛓ Blockchain Integration

### Web3 Features
- MetaMask wallet integration
- Ethereum blockchain payments
- Smart contract verification
- Gas optimization
- Multi-currency support

### Payment System
- Platform fee collection
- Automated payment verification
- Payment history tracking
- Refund processing
- Revenue analytics

## 📊 Analytics & Insights

### User Analytics
- Profile performance tracking
- Network growth analytics
- Content engagement metrics
- Job application success rates
- Skill development tracking

### Platform Analytics
- User growth and retention
- Revenue tracking and analysis
- Feature adoption metrics
- Performance monitoring
- Competitive analysis

### Business Intelligence
- Market trend analysis
- Industry insights
- Predictive analytics
- ROI tracking
- Performance benchmarking

## 🎯 Premium Features

### Advanced Search
- Premium search filters
- Saved search queries
- Search alerts and notifications
- Advanced filtering options
- Search analytics

### Enhanced Analytics
- Comprehensive analytics dashboard
- Custom report generation
- Data export capabilities
- Predictive insights
- Benchmarking tools

### Priority Support
- Dedicated customer support
- Priority feature requests
- Beta feature access
- Custom integrations
- Account management

## 🚀 Deployment

### Backend Deployment
1. Set up MongoDB Atlas cluster
2. Configure environment variables
3. Deploy to Heroku/Railway/Render
4. Set up monitoring and logging
5. Configure SSL certificates

### Frontend Deployment (Planned)
1. Build React application
2. Deploy to Vercel/Netlify
3. Configure environment variables
4. Set up custom domain
5. Enable CDN and caching

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

For support and questions:
- Create an issue in the repository
- Contact the development team
- Check the documentation files

## 🔮 Roadmap

### Phase 1: Foundation ✅
- Core authentication and user management
- Basic job posting and application system
- Blockchain payment integration
- AI-powered skill extraction and matching
- Social feed and networking features

### Phase 2: Enhancement 🚧
- Advanced messaging and communication
- Comprehensive analytics and insights
- Premium features and subscription system
- Advanced AI and machine learning
- Mobile application development

### Phase 3: Expansion 📋
- Video calling and virtual interviews
- Advanced document management
- Community and group features
- Learning and skill development platform
- Marketplace and freelance features

### Phase 4: Innovation 🔮
- AI-powered career coaching
- Virtual reality networking
- Blockchain-based credentials
- Advanced predictive analytics
- Global expansion and localization

---

**Built with ❤️ for the RizeOS Core Team Internship Assessment** #   R i z e O s - p r j  
 