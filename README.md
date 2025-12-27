# Gentellesse

A modern Next.js application for Lemonade Illustration Agency, featuring a responsive design with mobile navigation, art licensing content, and social media integration.

## 🚀 Tech Stack

- **Framework:** Next.js 15.3.6
- **React:** 19.0.1
- **TypeScript:** 5.x
- **Styling:** Tailwind CSS 4
- **UI Components:** shadcn/ui (Radix UI)
- **Icons:** Lucide React
- **Deployment:** Vercel

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** 20.x or higher
- **npm** or **yarn** package manager
- **Git** for version control

## 🛠️ Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Muskan255/gentellesse.git
   cd gentellesse
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

   Or if you're using yarn:
   ```bash
   yarn install
   ```

3. **Environment Setup:**
   - Create a `.env.local` file in the root directory (if needed)
   - Add any required environment variables

## 🏃 Running the Application

### Development Mode

Start the development server with Turbopack:

```bash
npm run dev
```

Or with yarn:

```bash
yarn dev
```

The application will be available at [http://localhost:3000](http://localhost:3000)

### Production Build

1. **Build the application:**
   ```bash
   npm run build
   ```

2. **Start the production server:**
   ```bash
   npm start
   ```

### Other Commands

- **Lint the code:**
  ```bash
  npm run lint
  ```

## 🚀 Deployment to Vercel

### Option 1: Deploy via Vercel Dashboard (Recommended)

1. **Push your code to GitHub:**
   ```bash
   git add .
   git commit -m "Your commit message"
   git push origin main
   ```

2. **Connect to Vercel:**
   - Go to [vercel.com](https://vercel.com)
   - Sign in with your GitHub account
   - Click "Add New Project"
   - Import your repository: `Muskan255/gentellesse`
   - Vercel will auto-detect Next.js settings

3. **Configure Build Settings:**
   - **Framework Preset:** Next.js (auto-detected)
   - **Root Directory:** `./` (root)
   - **Build Command:** `npm run build` (default)
   - **Output Directory:** `.next` (default)
   - **Install Command:** `npm install` (default)

4. **Environment Variables:**
   - Add any required environment variables in the Vercel dashboard
   - Go to Project Settings → Environment Variables

5. **Deploy:**
   - Click "Deploy"
   - Wait for the build to complete
   - Your site will be live at `https://your-project.vercel.app`

### Option 2: Deploy via Vercel CLI

1. **Install Vercel CLI:**
   ```bash
   npm i -g vercel
   ```

2. **Login to Vercel:**
   ```bash
   vercel login
   ```

3. **Deploy:**
   ```bash
   vercel
   ```

   For production deployment:
   ```bash
   vercel --prod
   ```

### Vercel Configuration

The project is already configured for Vercel. No additional configuration files are needed as Next.js is auto-detected.

## 📁 Project Structure

```
gentellesse/
├── public/                 # Static assets
│   └── header.jpg         # Header image
├── src/
│   ├── app/               # Next.js App Router
│   │   ├── layout.tsx    # Root layout
│   │   ├── page.tsx      # Home page
│   │   └── globals.css   # Global styles
│   ├── components/       # React components
│   │   ├── sections/     # Page sections
│   │   └── ui/           # shadcn/ui components
│   └── lib/              # Utilities and hooks
├── next.config.ts        # Next.js configuration
├── package.json          # Dependencies
└── tsconfig.json         # TypeScript configuration
```

## 🔧 Configuration

### Next.js Config

The `next.config.ts` includes:
- Image optimization with remote patterns
- TypeScript and ESLint build error handling
- Turbopack loader configuration

### Tailwind CSS

Tailwind CSS 4 is configured via PostCSS. Styles are defined in `src/app/globals.css`.

## 📱 Features

- ✅ Responsive design (mobile & desktop)
- ✅ Mobile hamburger navigation menu
- ✅ Art licensing content section
- ✅ Social media integration (LinkedIn, Instagram, X/Twitter, GitHub, Behance)
- ✅ Footer with office locations
- ✅ Optimized images with Next.js Image component
- ✅ TypeScript for type safety
- ✅ Modern UI with shadcn/ui components

## 🔒 Security

This project uses:
- **Next.js 15.3.6** (patched for CVE-2025-66478)
- **React 19.0.1** (patched for security vulnerabilities)

Make sure to keep dependencies updated for security patches.

## 📝 Scripts

- `npm run dev` - Start development server with Turbopack
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run lint` - Run ESLint

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is private and proprietary.

## 📧 Contact

For questions or support, please contact the development team.

---

**Built with ❤️ using Next.js**
