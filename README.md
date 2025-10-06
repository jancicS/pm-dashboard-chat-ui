# PM Dashboard Chat UI

A temporary Chat UI for testing the PM Dashboard system while development continues on the main application.

## 🎯 Purpose

This is a standalone Chat UI that allows end-users to test the AI chat functionality with uploaded documents while the main PM Dashboard system is being developed.

## 🌐 Live URLs

### Production (CloudFront CDN)
**`https://dk22ksyra56n3.cloudfront.net`**

### Development (S3 Website)
**`http://pm-dash-chat-ui-2025.s3-website.us-east-2.amazonaws.com`**

## 🚀 Features

- **@mention Support**: Reference specific documents with `@filename`
- **AI Chat Interface**: Real-time AI responses
- **Document Referencing**: Chat with uploaded documents
- **Source Attribution**: Automatic source document listing
- **Responsive Design**: Works on desktop and mobile

## 🛠️ Technology Stack

- **Framework**: Next.js 14
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **UI Components**: Radix UI, Shadcn UI
- **Deployment**: AWS S3 + CloudFront CDN

## 📋 How It Works

1. **Document Upload**: Users upload documents via the main PM Dashboard
2. **Document Processing**: Backend processes and stores documents in S3
3. **Chat Interface**: This UI connects to the same backend
4. **AI Responses**: Users can chat with documents using @mentions

## 🔧 Development

### Local Development
```bash
npm install
npm run dev
```

### Build for Production
```bash
npm run build
```

### Deploy to AWS
```bash
./deploy-chat-ui.sh
```

## 📁 Project Structure

```
ui/
├── src/
│   ├── app/                 # Next.js app router
│   ├── components/          # React components
│   ├── lib/                # Utilities and API
│   └── services/           # API services
├── public/                 # Static assets
├── deploy-chat-ui.sh       # Deployment script
├── setup-chat-ui-aws.sh    # AWS setup script
└── README.md               # This file
```

## 🔗 Backend Integration

This Chat UI connects to the PM Dashboard backend:
- **Backend URL**: `http://pm-dash-prod.eba-detyncxh.us-east-2.elasticbeanstalk.com`
- **S3 Bucket**: `pm-dash-file-uploads-2025`
- **API Endpoints**: `/api/chat`, `/api/documents`, `/api/upload`

## 🎨 UI Components

### Chat Interface
- Real-time message display
- @mention autocomplete
- Document reference display
- Source attribution

### Document Management
- Document list with refresh
- Document count display
- Upload status tracking

## 📱 Responsive Design

- **Desktop**: Full-featured interface
- **Mobile**: Optimized for touch interaction
- **Tablet**: Adaptive layout

## 🔐 Security

- **CORS**: Properly configured for backend communication
- **HTTPS**: CloudFront provides SSL encryption
- **Authentication**: Handled by backend API

## 🚀 Deployment

### Automatic Deployment
```bash
./deploy-chat-ui.sh
```

### Manual Deployment
```bash
npm run build
aws s3 sync out/ s3://pm-dash-chat-ui-2025 --delete
aws cloudfront create-invalidation --distribution-id E15W71WT9BAT1M --paths "/*"
```

## 📊 Monitoring

- **CloudFront**: CDN performance metrics
- **S3**: Storage and bandwidth usage
- **Backend**: API response times and errors

## 🔄 Updates

This Chat UI is updated independently from the main PM Dashboard system, allowing for:
- Quick feature testing
- User feedback collection
- Iterative improvements
- Parallel development

## 📞 Support

For issues with the Chat UI:
1. Check the browser console for errors
2. Verify backend connectivity
3. Test with different documents
4. Contact the development team

---

**Status**: Production Ready ✅  
**Last Updated**: October 3, 2025  
**Version**: 1.0.0
