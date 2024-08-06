## 1. Metadata Configuration

Site-wide metadata is configured in `_data/metadata.js`:

```javascript
module.exports = {
  title: "John Doe",
  url: "https://johndoe.com",
  icon: "/assets/images/author.jpg",
  language: "en",
  description: "Brief description of your website or yourself",

  author: {
    name: "John Doe",
    // email: "john@doe.com",
    url: "https://johndoe.com/about/",
    photo: "/assets/images/author.jpg",
    // Social media handles - remove or comment out any you don't use
    x: "johndoe",
    github: "johndoe",
    // linkedin: "johndoe",
    youtube: "johndoe",
    // facebook: "johndoe",
    // instagram: "johndoe",
    // pinterest: "johndoe",
  }
};
```


## 2. Tailwind CSS Configuration

Tailwind CSS is configured in `tailwind.config.js`. You can extend the default theme and add custom styles here.

```javascript
const defaultTheme = require('tailwindcss/defaultTheme')

module.exports = {
  content: ["./**/*.{html,njk,md}"],
  theme: {
    extend: {
      fontFamily: {
        sans: ['Inter', ...defaultTheme.fontFamily.sans],
      },
      typography: (theme) => ({
        DEFAULT: {
          css: {
            color: theme('colors.gray.900'),
            maxWidth: '65ch',
            img: {
              borderRadius: '6px',
            },
            h1: {
              fontWeight: '800',
            },
            h2: {
              fontWeight: '700',
            },
            h3: {
              fontWeight: '600',
            },
            'h4,h5,h6': {
              fontWeight: '500',
            },
            a: {
              color: theme('colors.blue.600'),
              '&:hover': {
                color: theme('colors.blue.800'),
              },
            },
          },
        },
        lg: {
          css: {
            h1: {
              fontSize: theme('fontSize.3xl')[0],
            },
            h2: {
              fontSize: theme('fontSize.2xl')[0],
            },
            h3: {
              fontSize: theme('fontSize.xl')[0],
            },
          },
        },
      }),
    },
  },
  plugins: [
    require('@tailwindcss/typography'),
  ],
}
```

## 3. PostCSS Configuration

PostCSS is configured in `postcss.config.js`. You can add custom plugins here.

```javascript
module.exports = {
  plugins: [
    require('postcss-import'),
    require('tailwindcss'),
    require('autoprefixer'),
  ],
}
```