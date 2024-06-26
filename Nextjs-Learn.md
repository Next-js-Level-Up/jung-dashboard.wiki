## CH2 - CSS Styling

- What is one benefit of using CSS modules?
    
    **Provide a way to make CSS classes locally scoped to components by default, reducing the risk of styling conflicts.**
    

### clsx적용

```powershell
import clsx from 'clsx';
 
export default function InvoiceStatus({ status }: { status: string }) {
  return (
    <span
      className={clsx(
        'inline-flex items-center rounded-full px-2 py-1 text-sm',
        {
          'bg-gray-100 text-gray-500': status === 'pending',
          'bg-green-500 text-white': status === 'paid',
        },
      )}
    >
    // ...
)}
```

## CH3 - Optimizing Fonts and Images

### Fonts

[Cumulative Layout Shift](https://vercel.com/blog/how-core-web-vitals-affect-seo) is a metric used by Google to evaluate the performance and user experience of a website. 



Next.js automatically optimizes fonts in the application when you use the `next/font` module. 

It downloads font files at build time and hosts them with your other static assets.

### Images

The `<Image>` Component is an extension of the HTML `<img>` tag, and comes with automatic image optimization, such as:

- Preventing layout shift automatically when images are loading.
- Resizing images to avoid shipping large images to devices with a smaller viewport.
- Lazy loading images by default (images load as they enter the viewport).
- Serving images in modern formats, like [[WebP](https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types#webp)](https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types#webp) and [[AVIF](https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types#avif_image)](https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types#avif_image), when the browser supports it.

- set the `width` and `height` of your images to avoid layout shift, these should be an aspect ratio **identical** to the source image.
- Images without dimensions and web fonts are common causes of layout shift due to the browser having to download additional resources.

### Reference

https://www.youtube.com/watch?v=XL3gth5Bmjw&ab_channel=ByteGrad

## CH4 - **Creating Layouts and Pages**

### Pages


Next.js uses file-system routing where **folders** are used to create nested routes. Each folder represents a **route segment** that maps to a **URL segment**.

### Layout

One benefit of using layouts in Next.js is that on navigation, only the page components update while the layout won't re-render. This is called [[partial rendering](https://nextjs.org/docs/app/building-your-application/routing/linking-and-navigating#4-partial-rendering)](https://nextjs.org/docs/app/building-your-application/routing/linking-and-navigating#4-partial-rendering):

Any UI you add to the root layout will be shared across **all** pages in your application

Since the new layout you've just created (`/app/dashboard/layout.tsx`) is unique to the dashboard pages,

## CH5 - Navigating Between Pages



`<Link>` allows you to do [[client-side navigation](https://nextjs.org/docs/app/building-your-application/routing/linking-and-navigating#how-routing-and-navigation-works)](https://nextjs.org/docs/app/building-your-application/routing/linking-and-navigating#how-routing-and-navigation-works) with JavaScript.
To improve the navigation experience, Next.js automatically code splits your application by route segments. 
Splitting code by routes means that pages become isolated. If a certain page throws an error, the rest of the application will still work.

whenever [`[<Link>](https://nextjs.org/docs/api-reference/next/link)`](https://nextjs.org/docs/api-reference/next/link) components appear in the browser's viewport, Next.js automatically **prefetches** the code for the linked route in the background.
By the time the user clicks the link, the code for the destination page will already be loaded in the background, and this is what makes the page transition near-instant!