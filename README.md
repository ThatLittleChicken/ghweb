# gentyo.ng

![Screenshot of the home page](/public/Screenshot.png)

This is the code for [gentyo.ng](https://gentyo.ng), the personal website of Gent Yong. It has six pages: Home, Education, Experience, Projects, Awards and Interests.

Behind the home page is a 3D home office, seen from inside the room. A desk sits next to a window that looks out at the mountains. There are no 3D models or photos in it. Your browser builds the whole room from code when the page loads. The framed painting on the wall is a new one every visit. Switching between light and dark mode changes the room from afternoon sun to night.

## How it's built

- **Next.js and React**, written in TypeScript, turned into a plain static website.
- **three.js** draws the 3D office.
- **Firebase** hosts the site.

## Run it on your computer

You need [Node.js](https://nodejs.org) installed.

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

## Change the content

All the words on the site are in [`data/content.ts`](data/content.ts). Photos for the Interests page go in `public/photos/`.

## Publish changes

Pushing to the `main` branch publishes the site automatically. Pull requests get their own preview link.

## Learn more

- [Development](docs/development.md): tools, commands, analytics and how publishing works.
- [Office scene](docs/office-scene.md): how the 3D room works and how to adjust it.
