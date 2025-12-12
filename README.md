# MalluX Kicks - E-commerce Shoe Store

A modern, full-featured e-commerce platform for selling sneakers and footwear, built with Next.js.

## Features

- 🛍️ **Product Management**: Add, edit, and delete products with full details
- 🤖 **AI-Powered Product Analysis**: Automatically extract product information from images using OpenAI GPT-4 Vision
- 💰 **Offer Management**: Create and manage promotional offers
- 📊 **Admin Dashboard**: Comprehensive admin panel with analytics, inventory, and order management
- 🛒 **Shopping Cart & Wishlist**: Full shopping experience with cart and wishlist functionality
- 🎨 **Modern UI**: Beautiful, responsive design with dark mode support

## Getting Started

### Prerequisites

- Node.js 18+ installed
- (Optional) OpenAI API key for AI image analysis feature

### Installation

1. Clone the repository
2. Install dependencies:

```bash
npm install
# or
yarn install
# or
pnpm install
```

3. (Optional) Set up OpenAI API key for AI features:

Create a `.env.local` file in the root directory:

```bash
OPENAI_API_KEY=your_openai_api_key_here
```

You can get your API key from [OpenAI Platform](https://platform.openai.com/api-keys).

**Note**: The AI feature will work without an API key, but will use mock data. For real AI analysis, you need to configure the API key.

4. Run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

5. Open [http://localhost:3000](http://localhost:3000) with your browser.

## AI Image Analysis

The admin product management includes an AI-powered image analysis feature:

1. Go to **Admin > Products**
2. Click **Add Product**
3. Paste an image URL in the "Main Image URL" field
4. Click the **AI Analyze** button
5. The AI will automatically extract:
   - Shoe model name
   - Category/type
   - Description
   - Colors
   - Sizes
   - Estimated price

The feature uses OpenAI's GPT-4 Vision API. Without an API key, it will use mock data for demonstration purposes.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
