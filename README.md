📊 Next.js CSV Upload Component
A production-ready CSV file upload component for Next.js with drag-and-drop support, validation, and preview functionality.
✨ Features

🎯 Drag & drop file upload
📁 CSV file validation
👀 Live data preview (first 10 rows)
🔒 File size limit (10MB)
🎨 Beautiful UI with Tailwind CSS
📊 Dynamic table rendering
🚀 TypeScript support
⚡ Server-side API route
🛡️ Error handling

🚀 Demo
Show Image
📦 Installation
bash# Clone the repository
git clone https://github.com/shamimhossain515419/nextjs-csv-upload.git
cd nextjs-csv-upload

# Install dependencies
npm install
# or
yarn install
# or
pnpm install

# Run development server
npm run dev
Open http://localhost:3000 to view the app.
🛠️ Tech Stack

Next.js 14+ (App Router)
React 18+
TypeScript
Tailwind CSS
react-dropzone - File upload
papaparse - CSV parsing

📚 Dependencies
json{
  "dependencies": {
    "next": "^14.0.0",
    "react": "^18.0.0",
    "react-dom": "^18.0.0",
    "react-dropzone": "^14.2.3",
    "papaparse": "^5.4.1"
  },
  "devDependencies": {
    "@types/papaparse": "^5.3.14",
    "typescript": "^5.0.0",
    "tailwindcss": "^3.3.0"
  }
}
Install packages:
bashnpm install react-dropzone papaparse
npm install --save-dev @types/papaparse
📁 Project Structure
nextjs-csv-upload/
├── app/
│   ├── api/
│   │   └── upload-csv/
│   │       └── route.ts          # API endpoint
│   ├── components/
│   │   └── CSVUploader.tsx       # Main component
│   ├── layout.tsx
│   └── page.tsx
├── public/
├── package.json
├── tsconfig.json
├── tailwind.config.js
└── README.md
🎯 Usage
1. Create the CSV Uploader Component
Create app/components/CSVUploader.tsx:
typescript'use client';

import { useCallback, useState } from 'react';
import { useDropzone } from 'react-dropzone';
import Papa from 'papaparse';

// ... (component code from artifact)
2. Create API Route
Create app/api/upload-csv/route.ts:
typescriptimport { NextRequest, NextResponse } from 'next/server';

export async function POST(request: NextRequest) {
  // ... (API code from artifact)
}
3. Use in Your Page
typescriptimport CSVUploader from './components/CSVUploader';

export default function Home() {
  return (
    <main className="min-h-screen bg-gray-50 py-8">
      <CSVUploader />
    </main>
  );
}
🔧 Configuration
File Size Limit
Modify in CSVUploader.tsx:
typescript// Current: 10MB
if (file.size > 10 * 1024 * 1024) {
  setError('File size should be less than 10MB');
  return;
}
Accepted File Types
typescriptaccept: {
  'text/csv': ['.csv'],
  // Add more formats:
  // 'application/vnd.ms-excel': ['.xls'],
  // 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet': ['.xlsx']
}
Preview Row Limit
typescript// Show first 10 rows
{data.slice(0, 10).map((row, idx) => (
  // Change 10 to any number
))}
🗄️ Database Integration
With Prisma
typescript// app/api/upload-csv/route.ts
import { prisma } from '@/lib/prisma';

export async function POST(request: NextRequest) {
  const { data } = await request.json();
  
  await prisma.user.createMany({
    data: data.map(row => ({
      name: row.name,
      email: row.email,
      // ... other fields
    })),
  });
  
  return NextResponse.json({ success: true });
}
With MongoDB
typescriptimport { MongoClient } from 'mongodb';

const client = new MongoClient(process.env.MONGODB_URI);

export async function POST(request: NextRequest) {
  const { data } = await request.json();
  
  await client.connect();
  const db = client.db('myDatabase');
  await db.collection('users').insertMany(data);
  
  return NextResponse.json({ success: true });
}
📝 CSV Format Example
csvname,email,age,city
John Doe,john@example.com,30,New York
Jane Smith,jane@example.com,25,Los Angeles
Bob Johnson,bob@example.com,35,Chicago
🐛 Troubleshooting
Issue: "Module not found: react-dropzone"
bashnpm install react-dropzone papaparse
Issue: TypeScript errors
bashnpm install --save-dev @types/papaparse @types/react @types/node
Issue: Tailwind styles not working
Ensure tailwind.config.js includes:
javascriptmodule.exports = {
  content: [
    './app/**/*.{js,ts,jsx,tsx}',
    './components/**/*.{js,ts,jsx,tsx}',
  ],
  // ...
}
🚀 Deployment
Vercel
bashvercel
Docker
dockerfileFROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
CMD ["npm", "start"]
🤝 Contributing

Fork the repository
Create your feature branch (git checkout -b feature/AmazingFeature)
Commit your changes (git commit -m 'Add some AmazingFeature')
Push to the branch (git push origin feature/AmazingFeature)
Open a Pull Request

📄 License
MIT License - feel free to use this in your projects!
👨‍💻 Author
Your Name

GitHub: @shamimhossain515419
LinkedIn: Your Profile

⭐ Show your support
Give a ⭐️ if this project helped you!
🔗 Related Projects

Next.js Documentation
react-dropzone
Papa Parse


Made with ❤️ using Next.js# nextjs-csv-upload
