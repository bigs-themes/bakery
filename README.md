# Default Theme Template

## 📋 Overview

Default Theme là template mặc định cho BigS Shop Manager với thiết kế hiện đại và màu sắc tươi sáng. Template này được thiết kế để cung cấp trải nghiệm người dùng tốt nhất với layout sạch sẽ và typography hiện đại.

## 🎨 Design Features

- **Modern Design**: Thiết kế hiện đại với layout sạch sẽ
- **Blue Color Palette**: Sử dụng bảng màu xanh dương chủ đạo
- **Responsive Layout**: Tương thích với mọi thiết bị
- **Clean Typography**: Font chữ Inter cho heading và body text
- **Component-based**: Cấu trúc component modular với Astro

## 🎯 Color Scheme

```css
Primary: #3b82f6 (Blue)
Secondary: #6b7280 (Gray)
Accent: #9ca3af (Light Gray)
Warning: #f59e0b (Orange)
Background: #f3f4f6 (Light Gray)
```

## 📁 Project Structure

```
default/
├── src/
│   ├── assets/
│   │   └── css/
│   │       └── card-styles.css
│   ├── components/
│   │   ├── AnnouncementBar.astro
│   │   ├── Footer.astro
│   │   ├── Header.astro
│   │   ├── Sidebar.astro
│   │   ├── home/
│   │   │   ├── Contacts.astro
│   │   │   ├── CustomerReviews.astro
│   │   │   ├── FeaturedCategories.astro
│   │   │   ├── FeaturedProducts/
│   │   │   ├── HeroSection.astro
│   │   │   ├── HotPromotions.astro
│   │   │   ├── LatestProducts.astro
│   │   │   └── RecentViews.astro
│   │   └── product/
│   │       ├── ProductCard.astro
│   │       ├── ProductGallery.astro
│   │       ├── ProductInfoThreeColumn.astro
│   │       └── ProductInfoTwoColumn.astro
│   ├── layouts/
│   │   └── Layout.astro
│   └── pages/
├── styles/
│   ├── base.css
│   └── tailwind.theme.css
├── utils/
│   ├── notify.js
│   └── notify.ts
└── package.json
```

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ 
- npm hoặc yarn

### Installation

```bash
# Clone template
git clone https://github.com/Bigs-Templates/default.git

# Install dependencies
npm install

# Start development server
npm run dev
```

### Development

```bash
# Development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 🎨 Customization

### Colors

Template sử dụng CSS custom properties để dễ dàng customize:

```css
:root {
  --color-primary: #3b82f6;
  --color-secondary: #6b7280;
  --color-accent: #9ca3af;
  --color-warning: #f59e0b;
  --color-background: #f3f4f6;
}
```

### Typography

```css
.heading-font {
  font-family: 'Inter', sans-serif;
}

.body-font {
  font-family: 'Inter', sans-serif;
}
```

### Layouts

Template hỗ trợ các layouts:

- **Homepage**: homepage-1, homepage-2
- **Product**: product-1, product-2

## 📱 Responsive Design

Template được thiết kế responsive với breakpoints:

- **Mobile**: < 768px
- **Tablet**: 768px - 1024px  
- **Desktop**: > 1024px

## 🧩 Components

### Core Components

- **Header**: Navigation và branding
- **Footer**: Links và thông tin công ty
- **Sidebar**: Navigation phụ
- **AnnouncementBar**: Thông báo quan trọng

### Homepage Components

- **HeroSection**: Banner chính
- **FeaturedProducts**: Sản phẩm nổi bật
- **FeaturedCategories**: Danh mục nổi bật
- **LatestProducts**: Sản phẩm mới nhất
- **CustomerReviews**: Đánh giá khách hàng
- **HotPromotions**: Khuyến mãi hot
- **RecentViews**: Xem gần đây
- **Contacts**: Thông tin liên hệ

### Product Components

- **ProductCard**: Card sản phẩm
- **ProductGallery**: Gallery hình ảnh
- **ProductInfoTwoColumn**: Thông tin 2 cột
- **ProductInfoThreeColumn**: Thông tin 3 cột

## 🔧 Configuration

### Tailwind CSS

Template sử dụng Tailwind CSS với custom theme:

```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: '#3b82f6',
        secondary: '#6b7280',
        accent: '#9ca3af',
        warning: '#f59e0b',
        background: '#f3f4f6'
      },
      fontFamily: {
        'heading': ['Inter', 'sans-serif'],
        'body': ['Inter', 'sans-serif']
      }
    }
  }
}
```

## 📦 Features

- ✅ Responsive design
- ✅ Modern typography
- ✅ Clean layout
- ✅ Blue color palette
- ✅ Component-based architecture
- ✅ TypeScript support
- ✅ Tailwind CSS integration
- ✅ Astro framework

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Authors

- **BigS Team** - *Initial work* - [BigS Templates](https://github.com/Bigs-Templates)

## 🙏 Acknowledgments

- Astro team for the amazing framework
- Tailwind CSS for the utility-first CSS framework
- Inter font family for beautiful typography
