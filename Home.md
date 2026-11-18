# Front End Fundamentals — Course Notes

> **Course:** Front End Fundamentals | **Author:** Zevensuy Rodriguez  
> A comprehensive reference guide covering the Internet, Web Publishing, HTML, CSS, JavaScript, and full-stack development with Express.js.

---

## Table of Contents

* [Access the Internet and WWW](#access-the-internet-and-www)
* [Publishing Your Website](#publishing-your-website)
* [Evolution of the WWW](#evolution-of-the-www)
* [What Is Your Role?](#what-is-your-role)
* [Environtment Setup](#Environment-Setup)
* [Intro to HTML](#intro-to-html)
* [Accessibility](#accessibility)
* [Understanding File Structure](#understanding-file-structure)
* [Intro to CSS](#intro-to-css)
* [Image Hosting & Copyright](#image-hosting--copyright)
* [Flex & Grid](#flex--grid)
* [Media Queries](#media-queries)
* [Google Fonts](#google-fonts)
* [Basics of JavaScript](#basics-of-javascript)
* [Intro to Express & Codespaces](#intro-to-express--codespaces)
* [Deploying with Render.com](#deploying-with-rendercom)

---

# Access the Internet and WWW

![Client-Server Network Diagram](images/hardwaremap.png)

Users access information on servers, in datastores, and in the cloud, by using **clients** — generally any client software that can interact with the internet and a device that has the [TCP/IP](#tcpip) protocol built in.

Examples of clients:
- Browsers like Safari, Chrome, Firefox, Microsoft Edge, etc.
- Certain apps like Dropbox, Teams, Slack, League of Legends
- The interfaces on smart fridges or an Apple Watch

## History

![Internet timeline from 1965 to 2020](images/image15.png)

### ARPANET

Originally a Department of Defense project, ARPANET was a network of connected computers at a few select universities. It was originally designed for transmitting files at **2.4 kbps**, later upgraded to **50 kbps**.

> 💡 A 1MB file (a little smaller than a photo taken on an iPhone) would take **58 minutes and 15 seconds** to transfer on a 2.4 kbps connection.

![ARPANET map December 1969](images/image30.png)
*A map of ARPANET from December 1969.*

![ARPANET map August 1972](images/image49.png)
*A map of ARPANET from August 1972.*  
Source: [http://som.csudh.edu/fac/lpress/history/arpamaps/](http://som.csudh.edu/fac/lpress/history/arpamaps/)


### Ethernet or Wifi

![Ethernet and Wifi](images/ethernetandwifi.png)


### TCP/IP (Transmission Control Protocol/Internet Protocol)

TCP/IP is a protocol for how information should be transmitted. It dictates how it will be packaged, sent, and received over a network.

![Circuit Switched vs Packet Switched](images/image11.png)

### Packets

Information, files, and messages are cut into small chunks — often called **packets** — that are then sent over a network. At the destination, the packets are reassembled.

![Packet routing diagram](images/image2.png)


### HTTP (Hyper Text Transfer Protocol)

HTTP is the foundation of data communication for the [World Wide Web](https://en.wikipedia.org/wiki/World_Wide_Web), where hypertext documents include hyperlinks to other resources that the user can easily access.  
→ [Wikipedia: HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol)

#### Client Request Example

```
GET / HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8
Accept-Language: en-GB,en;q=0.5
Accept-Encoding: gzip, deflate, br
Connection: keep-alive
```

#### Server Response Example

```
HTTP/1.1 200 OK
Date: Mon, 23 May 2005 22:38:34 GMT
Content-Type: text/html; charset=UTF-8
Content-Length: 155
Last-Modified: Wed, 08 Jan 2003 23:11:55 GMT
Server: Apache/1.3.3.7 (Unix) (Red-Hat/Linux)
ETag: "3f80f-1b6-3e1cb03b"
Accept-Ranges: bytes
Connection: close

<html>
  <head>
    <title>An Example Page</title>
  </head>
  <body>
    <p>Hello World, this is a very simple HTML document.</p>
  </body>
</html>
```

### HTTP Status Codes

| Range | Meaning |
|-------|---------|
| **1XX** | Informational — request received, continuing process |
| **2XX** | Successful — request was received, understood, and accepted |
| **3XX** | Redirection — further action needed to complete the request |
| **4XX** | Client Error — bad syntax or cannot be fulfilled |
| **5XX** | Server Error — server failed to fulfill a valid request |

**Chrome 404 Error** — In your Chrome address bar type: `chrome://dino`

![Chrome 404 Dino Game](images/image19.png)

**miami.edu 404 Error Example:**

![Miami.edu 404 Page](images/image5.png)

## Tim Berners-Lee

![Tim Berners-Lee](images/image45.png)

Inventor of the World Wide Web, HTML, the URL system, and HTTP.

The first website: https://info.cern.ch/hypertext/WWW/TheProject.html

![First Website](https://home.cern/wp-content/uploads/2026/05/Screenshot-World-Wide-Web-project-small-2-1024x619.png)

---


### Talking About the Web


| Term | Definition |
|------|-----------|
| **Internet** | A global system of interconnected computer networks that use TCP/IP to link billions of devices worldwide |
| **World Wide Web (www / W3)** | An information space where documents are identified by URIs, interlinked by hypertext links, and accessed via the internet |
| **Browser** | Software to access the WWW — Internet Explorer, Firefox, Chrome, Safari, Brave, Tor, etc. |
| **ISP** | Internet Service Provider — COX, AT&T, Comcast, Time Warner Cable, etc. |
| **HTTP/HTTPS** | Protocol used to exchange hypertext files |

📹 [AOL Dial-Up Sign On (YouTube)](https://www.youtube.com/watch?v=D1UY7eDRXrs)  
📖 [History of the World Wide Web](https://www.w3.org/History.html)

---

# Publishing Your Website

### Domain

- Choose a domain name and a top-level domain (TLD)
- [List of TLDs on Wikipedia](https://en.wikipedia.org/wiki/List_of_Internet_top-level_domains)

**Popular Registrars:**
- [Domain.com](http://domain.com/)
- [GoDaddy.com](http://godaddy.com/)
- [Namecheap.com](http://namecheap.com/)
- [Domains.Google](https://domains.google/)
- [Hover.com](https://www.hover.com/)

### Uniform Resource Locators (URL)

```
http://www.mywebsite.com/about-me/index.html
  A         B       C    D    E        F   G
```

| Letter | Part |
|--------|------|
| A | Protocol |
| B | Host Name |
| C | Domain Name |
| D | Top Level Domain |
| E | Folder / Directory |
| F | File Name |
| G | File Extension |

### Top Level Domains

| TLD | Stands For |
|-----|-----------|
| `.com` | Commercial |
| `.gov` | Government |
| `.mil` | Military |
| `.net` | Network |
| `.edu` | Education |
| `.int` | International |

→ [Full list of TLDs](https://en.wikipedia.org/wiki/List_of_Internet_top-level_domains)

### ICANN

**Internet Corporation for Assigned Names and Numbers** — an American multi-stakeholder nonprofit responsible for coordinating the maintenance and procedures of several databases related to the namespaces and numerical spaces of the Internet.

![ICANN structure diagram](images/image18.png)

#### How Are Top-Level Domains Proposed?

- Individuals, organizations, and companies can propose new top-level domains
- ICANN reviews all applications
- Running a TLD requires infrastructure contributing to the internet
- If multiple applicants apply for the same TLD, a period is given for negotiation; otherwise it goes to auction

→ [ICANN Application Process](https://newgtlds.icann.org/en/about/program)

**ICANN in the News:**
- [Internet guardians want to break web's language barriers](https://www.japantimes.co.jp/news/2021/12/10/world/icann-internet-language-barriers/)
- [Amazon prevails in battle for '.amazon' domain name](https://mashable.com/article/amazon-domain-name-icann-approved)
- [ICANN blocks controversial sale of .org domain to private equity firm](https://arstechnica.com/tech-policy/2020/05/icann-blocks-controversial-sale-of-org-domain-to-a-private-equity-firm/)

### DNS — Domain Name System

A domain name and its matching IP is called a **DNS Record**. When you type a web address:
1. Browser checks its **DNS cache**
2. If not found, message goes to **resolving nameservers** (run by your ISP)
3. If still not found, checks **root nameservers** (designated servers around the world)

![How Domain Name System Works](images/image37.png)

#### DNS Record Types

| Record | Description |
|--------|-------------|
| **Nameserver** | Special server that keeps all DNS records for a domain |
| **A Record** | "Address" record — the IP address for your domain |
| **CNAME** | Canonical Name — points a domain name to another domain name |
| **MX Record** | Mail Exchange — used for email addresses (e.g., `you@miami.edu`) |

### Hosting

#### Traditional File Hosting

In a traditional hosting environment, developers create files locally and use an **FTP client** to upload files to the server.

| Hosting Type | Description |
|-------------|-------------|
| **Shared Hosting** | Multiple websites hosted on the same server (think: one computer, multiple folders) |
| **VPS (Virtual Private Server)** | A virtual operating system on a server; allows backend code and applications |
| **Dedicated Server** | Files hosted on a single physical server; full control |

![Server rack](images/sharedhosting.png)

<!-- **FTP Client Example (Cyberduck):**

![Cyberduck FTP client screenshot](images/image16.jpg) -->

#### Content Management Systems (CMS)

- Template-based
- Limited HTML, CSS, & JS editability
- No-code website builders:
  - [Webflow](https://webflow.com/)
  - [WordPress](https://wordpress.com/)
  - [Squarespace](https://www.squarespace.com/)
  - [Wix](https://www.wix.com/)

---

## Evolution of the WWW

### Web 1.0 vs Web 2.0

| Feature | Web 1.0 (≈ 1991) | Web 2.0 (≈ 1999) |
|---------|-----------------|-----------------|
| Pages | Static | Dynamic |
| Storage | File system | Database managed |
| Content | HTML with tables/frames | Rich user experience |
| Interaction | Online guestbooks, GIFs | User participation, tagging |
| Services | — | SaaS, PaaS, IaaS |
| Access | Limited | Near universal |

**Web 1.0 Example:**

![Web 1.0 Geocities-style website](images/image50.png)
*[Example Geocities site](http://geocitiessites.com/TelevisionCity/Studio/4148/)*

**Web 2.0 Example:**

![Pinterest as Web 2.0 example](images/image34.png)
*[Pinterest](https://www.pinterest.com/) — folksonomy / tagging in action*

### Cookies

Small blocks of data created by a web server while a user is browsing a website, placed on the user's device by their web browser. Cookies:

- Enable web servers to store **stateful information** (e.g., shopping cart contents)
- **Track browsing activity** (buttons clicked, pages visited)
- **Save form data** (names, addresses, passwords, payment info)

![Cookie Monster eating a cookie](images/image8.png)

→ [Wikipedia: HTTP Cookie](https://en.wikipedia.org/wiki/HTTP_cookie)  
📹 [What are Cookies? (YouTube)](https://www.youtube.com/watch?v=DyO87X04Fj8)  
📹 [Parks and Recreation — Ron vs. Online Privacy (YouTube)](https://youtu.be/8xn1rO1oQmk?si=LhMF86LcHW5zO0Pc)

### What Is the Cloud?

**Cloud computing** is the ability for a computer to manage resources (data storage, computing power) without direct user management. It allows for a distributed model where servers can host applications dedicated to serving user data, media, or tasks.

![Cloud computing diagram](images/image35.png)

→ [Wikipedia: Cloud Computing](https://en.wikipedia.org/wiki/Cloud_computing)  
📹 [What is the Cloud? (YouTube with LEGO)](https://www.youtube.com/watch?v=vqlQr7eufx8)

**The Bottleneck Problem:**  
In traditional hosting, your service allocates finite resources (CPU, RAM, connections). What happens when your site goes viral? Cloud computing solves this by **scaling resources dynamically**.

### Platform as a Service (PaaS)

Cloud platforms that let users use programming languages to create applications that can **scale/replicate** as more users access them.

#### Common Backend Languages
- Python
- Ruby
- Java
- PHP
- JavaScript / Node.js

#### PaaS, SaaS, and IaaS Examples

| Platform | Examples |
|----------|---------|
| **PaaS** | AWS Elastic Beanstalk, Google App Engine, Magento Commerce |
| **SaaS** | Gmail, Slack, Microsoft Office 365 |
| **IaaS** | Amazon Web Services, Microsoft Azure, Google Compute Engine |

→ [More about PaaS](https://www.zendesk.com/blog/what-is-paas/)

### Web 3.0

Web 3.0 promises a **decentralized internet**.

![Stop trying to make it happen meme](images/image17.png)

#### Web 3.0 Characteristics
- **Semantic Web** — teaches computers what data means, evolving AI capabilities
- **Artificial Intelligence** — finds the best data possible
- **3D Graphics** — enables AR and VR access to the WWW (the metaverse)
- **Ubiquitous** — everything interconnected (lights, phone, fridge)
- **Blockchain** — cryptocurrency, NFTs

📹 [Bitcoin Explained with LEGO (YouTube)](https://www.youtube.com/watch?v=VLEUHAaVgXU)

**Web 3.0 in the News:**
- [What is Web 3.0? The Evolution of the Internet](https://blockgeeks.com/guides/web-3-0/)
- [Hype around Web 3 — Hackaday Editorial](https://hackaday.com/2022/01/20/unpicking-the-hype-around-web-3-whats-the-tech/)
- [Google WebXR Experiments](https://experiments.withgoogle.com/collection/webxr)
- [NFTs are helping artists solve a vital problem](https://www.theguardian.com/artanddesign/2021/apr/03/non-fungible-tokens-digital-art-artists)
- [One bitcoin transaction = ≈ 50 days of power for the average US household](https://www.cnet.com/personal-finance/crypto/bitcoin-mining-how-much-electricity-it-takes-and-why-people-are-worried/)
- [About Bluesky](https://techcrunch.com/2023/07/24/what-is-bluesky-everything-to-know-about-the-app-trying-to-replace-twitter/) and [Mastodon](https://techcrunch.com/2023/07/24/what-is-mastodon/)

**Discussion Questions:**
- Compare the characteristics of Web 1.0 → 3.0. Who is the intended audience?
- Is the blockchain necessary? Do we need to decentralize? What is an acceptable cost?

---

## What Is Your Role?

### Front-End Development

When making websites we generally use **3 technologies**:

| Technology | Role |
|-----------|------|
| **HTML** (HyperText Markup Language) | Structure — standard markup language for web pages |
| **CSS** (Cascading Style Sheets) | Presentation — markup language for styling HTML |
| **JavaScript** | Behavior — programming language for dynamic websites *(not related to Java)* |

#### Separation of Content and Presentation

![HTML CSS JS diagram](images/image1.png)

We use HTML to **structure** content, CSS to **present** it, and JavaScript to make things **dynamic**.  
CSS can create unique layouts for various screen sizes and devices.

![HTML CSS structure for multiple outputs](images/image36.png)


### Back-End Developer

Back-end development refers to the development of **server-side logic** that powers websites and apps from behind the scenes.

**Common Backend Languages:**
- Python · Ruby · Java · PHP · JavaScript/Node.js

# Environment Setup

#### Git

Git is a **version control system** that helps developers track changes to their code over time.

- Save snapshots of your project (**commits**)
- Revert to previous versions if needed
- Collaborate with others without overwriting each other's work

Think of it like a detailed history log for your code — making teamwork and experimentation much safer and more organized.

#### GitHub — [https://github.com/](https://github.com/)

GitHub is a **cloud-based platform** that hosts Git repositories online. It adds:
- Remote collaboration (multiple people, same project)
- Issue tracking and project management tools
- Pull requests for reviewing and merging code changes

> **Git is the tool. GitHub is the place where you use that tool with others.**

![Git vs Github](images/image52.png)

---

# Intro to HTML

HTML is a **markup language** used to structure content on the web. It tells the browser whether something is supposed to be an image, a list item, or a paragraph.

### Tags

Almost everything requires an opening and a closing tag. A key exception is when adding images.

### Document Structure

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Page Title</title>
  </head>
  <body>
    <h1>Main Heading</h1>
  </body>
</html>
```

| Tag | Purpose |
|-----|---------|
| `<!DOCTYPE html>` | Defines the document type |
| `<html>` | Defines an HTML document |
| `<head>` | Defines information about the document |
| `<title>` | Defines a title (visible in tabs, bookmarks, Google) |
| `<body>` | Defines the document's body |

### Comments

```html
<!-- YOUR COMMENT HERE -->
```

### Head-Level Tags

| Tag | Description |
|-----|-------------|
| `<link>` | Defines relationship between document and external resource |
| `<meta>` | Defines metadata about an HTML document |
| `<style>` | Defines CSS style information |
| `<script>` | Defines a client-side script |
| `<noscript>` | Alternate content for users without script support |

### Semantic Tags

→ [About Semantic Elements](http://vanseodesign.com/web-design/html5-semantic-elements/)

| Tag | Description |
|-----|-------------|
| `<div>` | Generic section with no special meaning |
| `<header>` | Defines a header for a document or section |
| `<nav>` | Defines navigation links |
| `<main>` | Specifies the main content of a document |
| `<footer>` | Defines a footer |
| `<section>` | Thematic grouping of content |
| `<article>` | Area of syndicated content (stands on its own) |
| `<aside>` | Content tangentially related to a page section |

> **Sections vs. Articles:** Think of sections like chapters of a book (all related). Articles are stories or blog posts that can stand on their own.

### Body Tags

| Tag | Description |
|-----|-------------|
| `<h1>`–`<h6>` | Headings |
| `<p>` | Paragraph |
| `<br>` | Single line break |
| `<ol>` | Ordered list |
| `<ul>` | Unordered list |
| `<li>` | List item |
| `<img>` | Image |
| `<a>` | Hyperlink |
| `<em>` | Emphasized text |
| `<strong>` | Important text |
| `<i>` | *Alternate voice or mood* |
| `<b>` | **Bold text** |
| `<span>` | Inline tag used with CSS |

### Tables

| Tag | Description |
|-----|-------------|
| `<table>` | Defines a table |
| `<tr>` | Table row |
| `<th>` | Header cell |
| `<td>` | Data cell |

### Block-level vs Inline Elements

| Type | Behavior | Examples |
|------|----------|---------|
| **Block-level** | Always starts on new line, takes full width | `h1–h6`, `p`, `div`, `section`, `header`, `main`, `footer` |
| **Inline** | Does not cause a line break | `em`, `strong`, `span`, `img` |

### Meta Tags

```html
<!-- Keywords for search engines -->
<meta name="keywords" content="HTML, CSS, XML, XHTML, JavaScript">

<!-- Page description -->
<meta name="description" content="Free Web tutorials on HTML and CSS">

<!-- Author -->
<meta name="author" content="John Doe">

<!-- Responsive viewport -->
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### Attributes

```html
<!-- Link to another page -->
<a href="page.html">Click here</a>

<!-- Link an image -->
<img src="image/um.jpg" alt="UM Logo">
```

### Image Width and Height

```html
<!-- Scale by width (height auto) -->
<img src="images/um.jpg" width="320">

<!-- Scale by height (width auto) -->
<img src="images/um.jpg" height="320">

<!-- Set exact dimensions (may stretch/compress) -->
<img src="images/penguin.jpg" width="320" height="320">
```

> **Note:** Once you learn CSS, image attributes are not necessary.

### More HTML Tags

#### Grouping
- `<figure>` — Specifies self-contained content
- `<figcaption>` — Defines a caption for a `<figure>`

#### Forms
| Tag | Description |
|-----|-------------|
| `<form>` | HTML form for user input |
| `<fieldset>` | Groups related form elements |
| `<label>` | Label for an element |
| `<input>` | Input control |
| `<button>` | Clickable button |
| `<select>` | Drop-down list |
| `<option>` | Option in a drop-down |
| `<textarea>` | Multiline text input |

#### Media
| Tag | Description |
|-----|-------------|
| `<iframe>` | Inline frame |
| `<embed>` | Container for external application |
| `<video>` | Video or movie |
| `<audio>` | Sound content |
| `<canvas>` | Draw graphics via scripting |

#### Text-Level
| Tag | Description |
|-----|-------------|
| `<s>` | Text no longer correct |
| `<small>` | Smaller text |
| `<abbr>` | Abbreviation or acronym |
| `<q>` | Short quotation |
| `<blockquote>` | Section quoted from another source |
| `<u>` | Underline |

### Special Characters
- [HTML Symbols](http://www.w3schools.com/html/html_symbols.asp)
- [HTML Entities](http://www.w3schools.com/html/html_entities.asp)

### Validation
When you are done building your page, run your code through the [HTML Validator](https://validator.w3.org/) to find errors, bugs, or warnings.

### Using AI to Generate Content
- [Adobe Firefly](https://firefly.adobe.com/)
- [Microsoft Copilot](https://copilot.microsoft.com/)

---

## Accessibility

Accessibility is the practice of making your websites usable by **as many people as possible** — including people with disabilities, mobile device users, and those with slow network connections.

→ [MDN: What is accessibility?](https://developer.mozilla.org/en-US/docs/Learn/Accessibility/What_is_accessibility)  
→ [Silktide Accessibility Simulator (Chrome Extension)](https://silktide.com/resources/toolbar/)

### Basic HTML Accessibility Rules

- ✅ Always provide **`alt` text** in images — helps screen readers identify content
- ✅ Videos with autoplay > 5 seconds must allow users to **stop** them; videos should be **muted by default**
- ✅ Websites should work in **portrait and landscape** modes
- ✅ Web pages should only scroll **horizontally OR vertically** — not both
- ✅ Use headings appropriately — only **1 `<h1>` per page**
- ✅ HTML content should follow a **logical reading order** regardless of layout
- ✅ Ensure text has enough **letter and line spacing**
- ✅ Maintain sufficient **contrast** between text color and background
- ✅ Use **descriptive link text** — "Click Here" is not good enough; "Read more about our latest product" is better

→ [Best practices for web accessibility (PDF)](https://silktide.com/app/uploads/2022/03/Best-practices-for-implementing-great-web-accessibility.pdf)

---

## Understanding File Structure

### Relative vs Absolute Links

#### Absolute Links

Locate the exact location of a file on a server — usually start with a protocol:

```html
<img src="http://www.mywebsite.com/images/um.jpg" alt="UM image">
```

> **Use absolute links** when the document is **not located on your server**.

#### Relative Links

Open files based on the relative location of the current file:

```html
<img src="images/um.jpg" alt="UM image">
```

> **Relative links can only be used on documents located on your server.**

→ [Read more: Absolute vs Relative Paths](https://www.coffeecup.com/help/articles/absolute-vs-relative-pathslinks/)

---

# Intro to CSS

### Before CSS

In the beginning, there was only flow — one element rendered after another. Layout required tables and extensive Photoshop-to-HTML workflows.

### What Is CSS?

CSS is the language used to modify how a website is **presented** — both how things *look* (color, size, opacity) and *where* things are (layout).

CSS goes in one of three places:
1. ✅ In an **external `.css` file** — preferred
2. ⚠️ In the `<head>` of an HTML document
3. ❌ In the `style` attribute of an HTML tag — avoid!

### How CSS Works

1. **Choose what to modify** using a **selector**
2. **Write modifications** as **declarations**

```css
p {
  color: blue;
}
```

- `p` = selector
- `color: blue;` = declaration
- `color` = property
- `blue` = value

### CSS Selectors

You can select:
- An HTML tag: `p`, `a`, `h1`, `img`, etc.
- A **class** (`.className`)
- An **id** (`#idName`)
- Any combination!

→ [CSS Selectors Almanac](https://css-tricks.com/almanac/selectors/)

### Using a Class

Think of a class like a last name — it can apply to one or many elements.

```css
.uni {
  color: green;
}
```

**Class naming conventions:**
- `camelCase`
- `PascalCase`
- `separate-with-hyphens`
- `separate_with_underscores` (snake_case)

> ⚠️ Classes are **case-sensitive**: `.title` ≠ `.Title`  
> ⚠️ A space in a class name creates **two classes**, not one.

### CSS Properties

#### Text Properties

| Property | Description |
|----------|-------------|
| `color` | Text color |
| `background-color` | Background color |
| `font-family` | Font |
| `font-size` | Font size |
| `font-weight` | Font weight |
| `text-decoration` | Underline, overline, etc. |
| `text-align` | Alignment |
| `list-style` | List style |
| `line-height` | Line height |
| `text-transform` | Uppercase/lowercase |
| `text-indent` | First-line indent |

→ [MDN CSS Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference)

#### Layout Properties

| Property | Description |
|----------|-------------|
| `border` | Element border |
| `padding` | Inner spacing |
| `margin` | Outer spacing |
| `width` | Element width |
| `height` | Element height |
| `display` | Display type |

### Box Model

```
┌──────────────────────────┐
│         Margin           │
│  ┌────────────────────┐  │
│  │      Border        │  │
│  │  ┌──────────────┐  │  │
│  │  │   Padding    │  │  │
│  │  │  ┌────────┐  │  │  │
│  │  │  │Content │  │  │  │
│  │  │  └────────┘  │  │  │
│  │  └──────────────┘  │  │
│  └────────────────────┘  │
└──────────────────────────┘
```

### The Cascade

The cascade determines which declarations win when multiple rules target the same element.  
→ [Interactive Cascade Article](https://wattenberger.com/blog/css-cascade)

**Recommended organization:**
1. HTML tag styles (top)
2. Classes
3. IDs (bottom)

### Colors

| Tool | Description |
|------|-------------|
| [ColorHexa](https://www.colorhexa.com/) | Color encyclopedia; convert RGB/Hex |
| [Adobe Color](https://color.adobe.com/create/color-wheel) | Color wheel |
| [Coolors](https://coolors.co/) | Fast color palette generator |
| [Canva Color Palette Generator](https://www.canva.com/colors/color-palette-generator/) | Palette from images |
| [Colors.lol](https://colors.lol/) | Overly descriptive palettes |
| [Happy Hues](https://www.happyhues.co/) | Color palettes in context |
| [CSS Color Words](https://www.w3.org/wiki/CSS/Properties/color/keywords) | Named colors |

### CSS Validation

Run your CSS through the [CSS Validator](https://jigsaw.w3.org/css-validator/) to find errors, bugs, or warnings.

---

## Image Hosting & Copyright

- Always strive to use images **you or your client owns**
- If not possible, **pay someone** to make images or use **royalty-free** images

### Royalty-Free Image Sources

- [Creative Commons Image Search](https://search.creativecommons.org/)
- [Open Clip Art](https://openclipart.org/)
- [Unsplash](https://unsplash.com/)
- [Pexels](https://www.pexels.com/)
- [Pixabay](https://pixabay.com/)
- [Wikimedia Commons](https://commons.wikimedia.org/wiki/Main_Page)

---

### CSS Position

Demo: [`positionexamples/index.html`](https://github.com/zevenrodriguez/CIM343-643-FrontEndFundemenals-ClassExamples/tree/main/positionexamples)

The `position` property controls how an element is placed in the document. This demo covers `static`, `relative`, `absolute`, and `sticky`.

#### static (default)

Every element starts as `position: static`. It follows normal document flow, and `top`/`left`/`right`/`bottom`/`z-index` have no effect.

```css
.box {
    /* no position set = static */
}
```

#### relative

The element stays in normal flow (its original space is reserved), but can be shifted from that position using `top`/`left`/`right`/`bottom`. Because it's still "in flow," other elements don't reposition around it — a shifted `relative` box can visually overlap its neighbors.

```css
.relative {
    position: relative;
    top: 20px;
    left: 40px;
}
```

#### absolute

The element is removed from normal flow entirely (other elements act like it isn't there) and is positioned relative to its **nearest positioned ancestor** — the closest parent with `position` set to anything other than `static`. If no ancestor is positioned, it's placed relative to the `<html>` element.

```css
.container {
    position: relative; /* becomes the reference point */
}

.absolute {
    position: absolute;
    top: 10px;
    right: 10px;
}
```

#### sticky

A hybrid of `relative` and `fixed`. The element scrolls normally until it reaches the offset you set (e.g. `top: 0`), then it "sticks" in place like `position: fixed` — but only while its parent container is in view. Once the parent scrolls out of view, the element unsticks and scrolls away with it.

```css
.sticky-nav {
    position: sticky;
    top: 0;
}
```

Requires at least one offset (`top`, `right`, `bottom`, or `left`) to work, and can be broken by an ancestor with `overflow: hidden/scroll/auto`.

#### Stacking order (`z-index`)

When positioned elements overlap, later elements in the DOM stack on top by default. Use `z-index` to override that order — higher values stack above lower ones. `z-index` only applies to positioned elements (anything other than `static`).

```css
.sticky-nav {
    position: sticky;
    top: 0;
    z-index: 10; /* keeps the nav above overlapping relative/absolute boxes */
}
```

#### Quick reference

| Value | Stays in normal flow? | Responds to offsets? | Positioned relative to |
|---|---|---|---|
| `static` | Yes | No | n/a |
| `relative` | Yes (space reserved) | Yes | Its own normal position |
| `absolute` | No | Yes | Nearest positioned ancestor |
| `sticky` | Yes, until threshold | Yes | Nearest scrolling ancestor |


## Flex & Grid

### Guide to Flexbox

→ [A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)  
*(Great for navigation layouts)*

### Guide to CSS Grid

→ [A Complete Guide to CSS Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)

---

## Media Queries

CSS has built-in functions to decide what CSS to display based on device/screen context.

### Breakpoints

Breakpoints can load CSS by:
- Screen
- Print
- Dimension
- Browser type

### Media Query in Style Tag

```css
/* Default: blue */
body {
  background-color: blue;
}

/* Larger than 600px: orange */
@media (min-width: 600px) {
  body {
    background-color: orange;
  }
}

/* Smaller than 400px: green */
@media (max-width: 400px) {
  body {
    background-color: green;
  }
}
```

→ [Responsive Sandbox Example](https://codesandbox.io/s/responsive-ub164t?file=/index.html)

### Loading Different CSS Documents

```html
<link rel="stylesheet" media="(min-width: 600px)" href="desktop.css">
<link rel="stylesheet" media="(max-width: 599px)" href="mobile.css">
```

→ [External CSS Sandbox Example](https://codesandbox.io/s/responsive-ub164t?file=/responsiveexternal.html)

### Meta Viewport Tag

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

---

## Opportunities for Self-Learning

- [Learn CSS](https://web.dev/learn/css/) from Google
- [CSS Grid](https://cssgrid.io/) — free video course from Wes Bos
- [freeCodeCamp](https://www.freecodecamp.org/) — free resources for web, data analysis, and more

---

## Google Fonts

1. Go to [fonts.google.com](https://fonts.google.com/)
2. Find a font you like and open its specimen page
3. Pick the styles you want (recommend: normal weight, italic, bold, bold italic)
4. Embed using `@import` — paste at the **top of your CSS file**:

```css
@import url('https://fonts.googleapis.com/css2?family=YourFont:wght@400;700&display=swap');

body {
  font-family: 'YourFont', sans-serif;
}
```

### Quick Domain Name Tips

- Remember you **don't own** your domain — you pay a yearly fee
- Stick with **`.com`** — most popular and easy to remember
- Keep it **short, easy to pronounce and spell**
- Avoid **numbers or hyphens**
- Use [domain name generators](https://www.wpbeginner.com/showcase/14-best-free-domain-name-generators-on-the-internet/) for ideas

---

# Basics of JavaScript

### Accessing the DOM

The **DOM (Document Object Model)** is a programming interface used by web browsers to represent and interact with HTML documents.

| Term | Meaning |
|------|---------|
| **Document** | The web page (HTML or XML) |
| **Object** | Every part of the document treated as an object |
| **Model** | A tree-structured representation of the document |

**Why is the DOM important?**  
JavaScript can dynamically:
- Change text or images on a page
- Add or remove HTML elements
- Respond to user interactions (clicks, form submissions)

### Anatomy of Code

| Building Block | Description |
|---------------|-------------|
| **Variable** | Symbolic representation of numbers, letters, words, and booleans |
| **Function** | A modular block of code that can be called throughout your program |
| **Class** | A collection of functions and variables that work together |
| **Library** | A collection of classes that facilitate specific tasks |

### Programming Languages

#### Compiled Languages
The source code is translated into lower-level machine instructions specific to a processor.

```
Examples: C, C++, Rust, Go
```

#### Interpreted Languages
A decoding layer reads and executes code line by line.

```
Examples: JavaScript, Python, Ruby, PHP
```

| | Pros | Cons |
|-|------|------|
| **Interpreted** | Not hardware-specific · Portable | Slower · Higher memory usage |

### What Is a Variable?

A variable is a container or label that stores a value so you can use and manipulate it later.

```javascript
let name = "Zevensuy";
let age = 35;
let isLecturer = true;
```

| Keyword | Behavior |
|---------|----------|
| `let` | Allows changing the value later |
| `const` | Keeps the value constant (unchangeable) |
| `var` | Older way of declaring variables (still works) |

### Debugging Code

```javascript
"use strict"; // Enables strict mode
let message = "Print out this message";

console.log(message);         // Logs to browser console
alert(message);               // Displays alert dialog

// Updates an HTML element's inner text
document.querySelector("#heading1").innerText = message;
// Or alternatively:
document.getElementById("heading1").innerText = message;
```

→ [Debug Code Example](https://github.com/zevenrodriguez/CIM343-643-FrontEndFundemenals-ClassExamples/blob/main/jsexamples/js/debug.js)  
→ [Visit Demo Site](https://www.zevenrodriguez.com/CIM343-643-FrontEndFundemenals-ClassExamples/jsexamples/)

### Modifying HTML Elements and CSS

**JavaScript:**
```javascript
"use strict";
let redClickBox = document.getElementById("redClick");

redClickBox.classList.add("clickBox");

redClickBox.addEventListener("click", function() {
    document.querySelector("body").style.backgroundColor = "blue";
});

redClickBox.addEventListener("mouseover", function() {
    redClickBox.style.backgroundColor = "rgba(0, 128, 0, 1.0)";
});

redClickBox.addEventListener("mouseout", function() {
    redClickBox.style.backgroundColor = "red";
});
```

**CSS:**
```css
.clickBox {
    width: 200px;
    height: 200px;
    background-color: red;
    transition: background-color 0.3s ease;
}
```

**HTML:**
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="css/style.css">
    <script src="js/clicking.js" defer></script>
</head>
<body>
    <h1 id="heading1"></h1>
    <div id="redClick">
        <p>Click me!</p>
    </div>
</body>
</html>
```

### Show and Hide

**JavaScript:**
```javascript
"use strict";
let showButton = document.getElementById("show");
let hideButton = document.getElementById("hide");
let toggleButton = document.getElementById("toggle");
let showHideBox = document.getElementById("showHideBox");
let showHideState = false;

showButton.addEventListener("click", function() {
    showHideBox.classList.remove("hide");
});

hideButton.addEventListener("click", function() {
    showHideBox.classList.add("hide");
});

toggleButton.addEventListener("click", function() {
    if (showHideState == true) {
        showHideBox.classList.remove("hide");
        showHideState = false;
    } else {
        showHideBox.classList.add("hide");
        showHideState = true;
    }
});
```

**CSS:**
```css
.showHideContainer {
    width: 300px;
    height: 150px;
    background-color: lightgray;
    margin-top: 10px;
    display: block;
    padding: 10px;
    box-sizing: border-box;
    transition: opacity 0.5s ease;
    opacity: 1;
    visibility: visible;
}

/* Hidden state */
.showHideContainer.hide {
    opacity: 0;
    visibility: hidden;
    transition: opacity 0.5s ease;
}
```

---

# Intro to Express & Codespaces

> **Node.js is the engine. Express.js is the car built around the engine.**

### Part 1: What Is Node.js?

Before Node.js, JavaScript **only lived in the web browser**. Node.js is a **"JavaScript runtime"** — a program that lets you run JavaScript **outside of the browser**, directly on a server.

With just Node.js, you can:
- Access and write files on the server
- Connect to databases
- Create a basic web server

But doing this with *only* Node.js is repetitive and low-level.

### Part 2: What Is Express.js?

**Express.js is a web framework for Node.js** — pre-written JavaScript code that sits on top of Node.js to make server development dramatically easier.

#### 1. Routing

```javascript
// User visits http://your-site.com/
app.get('/', (request, response) => {
  response.send('Welcome to the homepage!');
});

// User visits http://your-site.com/profile
app.get('/profile', (request, response) => {
  response.send('Here is your profile page.');
});

// User sends data to http://your-site.com/login
app.post('/login', (request, response) => {
  // Code to check username and password
  response.send('You are now logged in.');
});
```

#### 2. Middleware

Think of middleware as **security checkpoints at an airport**. The request goes through a series of checkpoints before reaching the final response.

Common uses:
- **Authentication** — check if a user is logged in
- **Logging** — log every request for debugging
- **Data Parsing** — `express.json()` parses JSON data automatically

#### 3. Request and Response Objects

| Method | Description |
|--------|-------------|
| `response.send()` | Send back text, HTML, or anything |
| `response.json()` | Send a JavaScript object as JSON |
| `response.status(404)` | Set the HTTP status code |
| `response.redirect('/login')` | Redirect a user |
| `request.body` | Data sent in a POST request |
| `request.params` | Dynamic parts of a URL (e.g., `123` in `/users/123`) |

### Summary Table

| Concept | Analogy | What It Actually Is |
|---------|---------|---------------------|
| **Node.js** | The Engine | JavaScript runtime; runs JS on a server |
| **Express.js** | The Car | Framework built on Node.js for web apps |
| **Routing** | GPS / Road Map | Directs URLs to the correct functions |
| **Middleware** | Security Checkpoints | Functions that run between request and response |

### Understanding HTTP Methods

| Method | CRUD | Description |
|--------|------|-------------|
| `GET` | **R**ead | Retrieves data |
| `POST` | **C**reate | Submits new data to create a resource |
| `PUT` | **U**pdate | Replaces an existing resource entirely |
| `DELETE` | **D**elete | Deletes a specified resource |

#### GET (Read)
```
GET /users       → "Get me a list of all users."
GET /users/123   → "Get me the user with ID 123."
```

#### POST (Create)
```
POST /users  (body: { "username": "new_user", "password": "123" })
→ "Create a new user with this information."
```

#### PUT (Update / Replace)
```
PUT /users/123  (body: { "username": "updated_user", "email": "new@email.com" })
→ "Replace user 123's entire record with this new data."
```

> 💡 **PATCH** is for partial updates (just one field), while **PUT** replaces the whole resource.

#### DELETE
```
DELETE /users/123  → "Delete the user with ID 123."
```

### RESTful URLs

A **RESTful URL** is a clean, predictable web address that points to a specific **resource**.

- **The URL is the noun (filing cabinet)**
- **The HTTP Method is the verb (action)**

#### Core Rules

**1. Use Nouns, Not Verbs**

| ❌ Bad | ✅ Good |
|--------|---------|
| `POST /createNewUser` | `POST /users` |
| `GET /getStudent/123` | `GET /students/123` |
| `POST /updateProduct/45` | `PUT /products/45` |
| `GET /deletePost/7` | `DELETE /posts/7` |

**2. Use Plural Nouns**
- `/users` → entire collection
- `/users/123` → one specific user

**3. Show Hierarchy for Relationships**
- `GET /posts/77/comments` — all comments for post #77
- `GET /users/123/orders` — all orders for user #123

### Putting It All Together: /students Example

| Action | HTTP Method | URL | Meaning |
|--------|------------|-----|---------|
| Read all | `GET` | `/students` | Get list of all students |
| Read one | `GET` | `/students/123` | Get student with ID 123 |
| Create | `POST` | `/students` | Create a new student |
| Update | `PUT` | `/students/123` | Replace student 123 |
| Delete | `DELETE` | `/students/123` | Delete student 123 |


# Node.js + Express + hbs Starter

### https://github.com/zevenrodriguez/FF-GS-Express


Build a small web server with **Express** that uses **hbs** (Handlebars) templates to render a page from data. Everything runs in **GitHub Codespaces**, so you don't need to install anything on your computer.

Tested with Node 22, express 5.3, and hbs 4.4.

---

## Final folder structure

```
your-repo/
├── .gitignore
├── app.js
├── package.json
├── package-lock.json
├── README.md
├── assets/            (images for this README)
├── node_modules/      (created by npm, not pushed to GitHub)
├── public/            (optional: CSS, images, browser JS)
└── views/
    ├── layout.hbs
    ├── home.hbs
    ├── animalloop.hbs
    ├── survey.hbs     (Part 2)
    └── response.hbs   (Parts 2 and 3)
```

---

## Step 0 – Open your repo in a Codespace

1. Go to your repository on GitHub.
2. Click the green **Code** button, then the **Codespaces** tab.
3. Click **Create codespace on main**.
4. Wait for VS Code to load in the browser. The terminal is at the bottom. If you don't see it, use **Terminal → New Terminal**.

Node and npm come preinstalled in Codespaces. Check with:

```bash
node -v
npm -v
```

> Make sure the terminal is in the **same folder** as your project. In Codespaces that's usually `/workspaces/<your-repo-name>`. Run `pwd` to check.

---

## Step 1 – Create the project and install packages

```bash
npm init -y
npm install express hbs
```

- `npm init -y` creates `package.json`, which lists your project's packages and scripts.
- `npm install express hbs` downloads both packages into `node_modules/` and adds them to `"dependencies"`.

Check that both installed:

```bash
npm ls
```

You should see `express@5.x` and `hbs@4.x`.

---

## Step 2 – Add `.gitignore` and a start script

Create a file named `.gitignore` with one line:

```
node_modules/
```

This keeps the large `node_modules/` folder off GitHub. Anyone who clones the repo runs `npm install` to get it back.

Next, open `package.json` and add a `start` line inside `"scripts"`. Put a comma after the line before it:

```json
{
  "name": "your-repo",
  "version": "1.0.0",
  "main": "app.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "node app.js"
  },
  "dependencies": {
    "express": "^5.3.0",
    "hbs": "^4.4.0"
  }
}
```

Now `npm start` runs `node app.js` for you.

---

## Step 3 – Write `app.js`

```js
const express = require("express");
const app = express();
const port = 3000;

// Set up hbs: one line, no require needed
app.set("view engine", "hbs");

// Serve files from the "public" folder (HTML, CSS, JS)
app.use(express.static("public"));

// A simple route
app.get("/", (req, res) => {
  res.send("Hello from Express!");
});

// A simple handlebars example
app.get("/home", (req, res) => {
  res.render("home", { title: "My Home Page" });
});

// Loop over an array in a template
app.get("/animalloop", (req, res) => {
  res.render("animalloop", {
    title: "My Animals",
    animals: ["narwhal", "penguin", "seal"]
  });
});

// A route that sends JSON
app.get("/api/animals", (req, res) => {
  res.json(["narwhal", "penguin", "seal"]);
});

app.listen(port, () => {
  console.log(`Server running at http://localhost:${port}`);
});
```

- `res.send(...)` sends plain text or HTML back to the browser.
- `app.set("view engine", "hbs")` tells Express to look in `views/` for `.hbs` files. You don't need `require("hbs")`.
- `res.render("animalloop", {...})` fills in `views/animalloop.hbs` with the data and sends the HTML.
- `res.json(...)` sends data instead of a page. You'll use that with `fetch()` later.

---

## Step 4 – Create the views

Make a folder named `views` with three files in it.

**`views/layout.hbs`** is the page shell every page shares. hbs uses a file with this exact name automatically.

```html
<!DOCTYPE html>
<html>
<head><title>Express + hbs</title></head>
<body>
  {{{body}}}
</body>
</html>
```

**`views/home.hbs`** is the content that goes where `{{{body}}}` is:

```html
<h1>{{title}}</h1>
```

**`views/animalloop.hbs`** loops over the `animals` array:

```html
<h1>{{title}}</h1>
<ul>
  {{#each animals}}
    <li>{{this}}</li>
  {{/each}}
</ul>
```

| Syntax | What it does |
| --- | --- |
| `{{title}}` | Inserts a value, with HTML escaped for safety |
| `{{{body}}}` | Inserts raw HTML (used only for the page content in the layout) |
| `{{#each animals}} ... {{/each}}` | Loops over an array, like a `for` loop |
| `{{this}}` | The current item inside `#each` |

To add CSS, create `public/style.css` and add `<link rel="stylesheet" href="/style.css">` inside `<head>` in the layout.

---

## Step 5 – Run it in Codespaces

```bash
npm start
```

You'll see `Server running at http://localhost:3000`. In a Codespace, don't click that link. Use the forwarded address instead:

1. A pop-up appears in the bottom-right corner: **"Your application running on port 3000 is available."** Click **Open in Browser**.
2. If you missed the pop-up, open the **Ports** tab (next to Terminal), find port **3000**, and click the globe icon.

The page opens at an address like `https://<codespace-name>-3000.app.github.dev` and shows **Hello from Express!** Add these to the end of the address to try the other routes:

| Add to the address | You'll see |
| --- | --- |
| `/home` | The `home.hbs` page |
| `/animalloop` | The list of animals from `animalloop.hbs` |
| `/api/animals` | The raw JSON |

Press **Ctrl+C** in the terminal to stop the server. After you change `app.js`, stop and restart the server to see your changes. Changes to `.hbs` files show up when you refresh the page.

---

## Step 6 – Commit and push

From the terminal:

```bash
git add .
git commit -m "Add Express + hbs app"
git push
```

You can also use the **Source Control** icon in the left sidebar: type a message, click **Commit**, then **Sync Changes**.

Codespaces is already signed in to GitHub, so you won't be asked for a password.

---

## Troubleshooting

| Problem | Cause | Fix |
| --- | --- | --- |
| `Error: Cannot find module 'hbs'` | hbs isn't installed in this folder | Run `npm install hbs` in the folder that has `package.json` and `app.js`, then `npm start` again |
| `npm start` gives a JSON parse error | A missing or extra comma in `package.json` | Every line in `"scripts"` except the last needs a comma |
| `Missing script: "start"` | No start script, or it's in the wrong place | Add `"start": "node app.js"` inside `"scripts"` |
| Home page ignores your template | `public/index.html` exists and is served first | Delete or rename `public/index.html` |
| `Failed to lookup view "home"` | The file is misnamed or in the wrong folder | It must be `views/home.hbs` |
| `EADDRINUSE: port 3000` | The server is already running | Press Ctrl+C in the other terminal, or change `port` |
| No pop-up and nothing in the Ports tab | The server isn't running | Check the terminal for errors and run `npm start` again |
| Fresh Codespace says modules are missing | `node_modules/` isn't in GitHub | Run `npm install` first |

> **GitHub Pages can't run this app.** Pages only hosts static files (HTML, CSS, browser JS). A Node server has to run with `npm start` in a Codespace or on a computer.

---

# Part 2 – Processing a Form

The browser shows a form. When the user clicks **Submit**, the form data goes to the server. The server reads it and renders a response page.

```
GET  /form   →  show the form       (views/survey.hbs)
POST /form   →  read the data, show the response (views/response.hbs)
```

## Step 1 – Let Express read form data

In `app.js`, add this line **above your routes**, next to `express.static`:

```js
app.use(express.urlencoded({ extended: true }));
```

Without it, `req.body` is `undefined`.

## Step 2 – Create the form in `views/survey.hbs`

```html
<h1>Favorite Animal Survey</h1>

<form action="/form" method="POST">
  <label for="name">Your name:</label>
  <input type="text" id="name" name="name" required>

  <label for="animal">Favorite animal:</label>
  <select id="animal" name="animal">
    <option value="narwhal">Narwhal</option>
    <option value="penguin">Penguin</option>
    <option value="seal">Seal</option>
  </select>

  <button type="submit">Submit</button>
</form>
```

- `action="/form"` is the route the data is sent to.
- `method="POST"` sends the data in the request body.
- Each input's **`name`** becomes a key in `req.body`, so `name="name"` becomes `req.body.name`.

## Step 3 – Create the response page in `views/response.hbs`

```html
<h1>Thanks, {{name}}!</h1>
<p>Your favorite animal is the <strong>{{animal}}</strong>.</p>
<a href="/form">Submit another</a>
```

## Step 4 – Add the two routes in `app.js`

```js
// Show the form
app.get("/form", (req, res) => {
  res.render("survey", { title: "Survey" });
});

// Process the form
app.post("/form", (req, res) => {
  const name = req.body.name;
  const animal = req.body.animal;

  console.log("Form received:", req.body);

  res.render("response", {
    title: "Thanks!",
    name: name,
    animal: animal
  });
});
```

The `GET` and `POST` routes can share the same path. Express picks the route by the request's method.

## Step 5 – Test it

1. Stop the server with **Ctrl+C**, then run `npm start` again.
2. Open your Codespace URL and add `/form` to the end.
3. Fill in the form and click **Submit**.
4. You should see the response page. The terminal also shows `Form received: { name: '...', animal: '...' }`.

## Form troubleshooting

| Problem | Fix |
| --- | --- |
| `Cannot read properties of undefined (reading 'name')` | Add `app.use(express.urlencoded({ extended: true }))` above the routes |
| `Cannot POST /form` | Add the `app.post("/form", ...)` route, then restart the server |
| A value shows up blank | The input's `name` attribute must match what you read from `req.body` |
| Your changes don't appear | Restart the server after you edit `app.js` |

> **Safe by default:** `{{name}}` escapes HTML. If someone types `<b>hi</b>`, it shows as text instead of bold.

## Bonus – Sending data in the URL (route parameters)

A form isn't the only way to send data to the server. You can also put it **right in the URL**. A route parameter is a part of the path that starts with a colon (`:`). Express saves whatever is typed there in `req.params`.

```js
app.get("/:name", (req, res) => {
  res.send("My name is: " + req.params.name);
});
```

| You visit | `req.params.name` | Page shows |
| --- | --- | --- |
| `/Zeven` | `"Zeven"` | My name is: Zeven |
| `/penguin` | `"penguin"` | My name is: penguin |

The word after the colon becomes the key. `/:name` gives you `req.params.name`, and `/:animal` would give you `req.params.animal`.

### Order matters

`/:name` matches **any** single word after `/`, including `/form` and `/clear`. Express uses the first route that matches, so put this route **last**, below all your other routes:

```js
app.get("/form", ...);     // checked first
app.post("/form", ...);
app.get("/clear", ...);

app.get("/:name", ...);    // checked last, catches everything else
```

If `/:name` is at the top, visiting `/form` shows "My name is: form" instead of your form.

> You may see `My name is: favicon.ico` in the terminal or browser. That's the browser asking for the tab icon, and `/:name` caught that request too.

### More than one parameter

```js
app.get("/vote/:animal/:count", (req, res) => {
  res.send(req.params.animal + " got " + req.params.count + " votes");
});
```

Visiting `/vote/seal/5` shows **seal got 5 votes**. Starting the path with a fixed word like `/vote/` also keeps this route from catching `/form`.

### Use it with hbs

```js
app.get("/hello/:name", (req, res) => {
  res.render("hello", { name: req.params.name });
});
```

`views/hello.hbs`:

```html
<h1>Hello, {{name}}!</h1>
```

`res.render` with `{{name}}` escapes HTML, so it's safer than building HTML with `res.send` when the text comes from the URL.

### Form data vs. URL data

| | Form (`POST`) | Route parameter |
| --- | --- | --- |
| Where the data is | In the request body | In the URL path |
| How you read it | `req.body.name` | `req.params.name` |
| Needs `express.urlencoded`? | Yes | No |
| Can be bookmarked or shared? | No | Yes |

---

# Part 3 – Counting Votes with a Cookie

A **cookie** is a small piece of data the server asks the browser to save. The browser sends it back with every request, so the server can remember things between form submissions.

In this part, the cookie keeps a **count for each animal**. Every time you vote, that animal's count goes up by 1, and the response page shows the totals.

```
1. Browser POSTs the form, sending along its "votes" cookie (if it has one)
2. Server reads the cookie   → { narwhal: 0, penguin: 1, seal: 2 }
3. Server adds 1 to the vote → { narwhal: 0, penguin: 1, seal: 3 }
4. Server sends the updated cookie back with the response page
```

## Step 1 – Install cookie-parser

```bash
npm install cookie-parser
```

## Step 2 – Turn it on in `app.js`

At the top, next to the other `require` lines:

```js
const cookieParser = require("cookie-parser");
```

Below `express.urlencoded(...)`, above the routes:

```js
app.use(cookieParser());
```

Now `req.cookies` holds every cookie the browser sent.

## Step 3 – Update the POST route

Replace your `app.post("/form", ...)` route with:

```js
app.post("/form", (req, res) => {
  const animal = req.body.animal;

  // 1. Start every animal at 0 votes
  let votes = {
    narwhal: 0,
    penguin: 0,
    seal: 0
  };

  // 2. If the browser already has a votes cookie, use those counts instead
  if (req.cookies.votes !== undefined) {
    votes = req.cookies.votes;
  }

  // 3. If this animal isn't in the list yet, start it at 0
  if (votes[animal] === undefined) {
    votes[animal] = 0;
  }

  // 4. Add 1 vote to the animal they picked
  votes[animal] = votes[animal] + 1;

  // 5. Save the updated counts back to the cookie
  res.cookie("votes", votes, { maxAge: 7 * 24 * 60 * 60 * 1000 });

  res.render("response", {
      votes: votes
  });
});
```

- `votes` is an **object**: each animal is a key, and its value is that animal's count.
- `votes[animal]` uses the variable as the key. If `animal` is `"seal"`, it's the same as `votes.seal`.
- Step 3 matters if you add a new `<option>` to the form later. Without it, the new animal would start as `undefined + 1`, which is `NaN`.
- `res.render("response", { votes: votes })` passes only `votes` to the page, so `response.hbs` can use `{{votes}}` but not `{{name}}` or `{{animal}}`. That's why the route no longer reads `req.body.name`.
- `res.cookie("votes", votes)` can save an object. Express turns it into text, and cookie-parser turns it back into an object on the next request.

### Why `maxAge`?

`maxAge` sets how long the browser keeps the cookie. Without it, the votes disappear when the student closes the browser.

- **Without `maxAge`:** it's a session cookie, deleted when the browser closes, so the counts start over at 0 next time.
- **With `maxAge`:** the browser keeps it for that amount of time, even after it's closed and reopened.

`maxAge` is in **milliseconds**, so the math works out to 7 days:

```
7 days × 24 hours × 60 minutes × 60 seconds × 1000 milliseconds
= 604,800,000 milliseconds
= 1 week
```

It's optional. If you don't need the votes to last, the simplest version is:

```js
res.cookie("votes", votes);
```

Or you can make the time easier to read and change:

```js
const oneWeek = 7 * 24 * 60 * 60 * 1000;
res.cookie("votes", votes, { maxAge: oneWeek });
```

> **Try it:** set `maxAge: 60000` (one minute). Vote, wait a minute, refresh, and watch the counts reset.

## Step 4 – Add a route to clear the counts

```js
app.get("/clear", (req, res) => {
  res.clearCookie("votes");
  res.redirect("/form");
});
```

## Step 5 – Show the totals in `views/response.hbs`

```html
<h2>Your vote totals</h2>
<ul>
  {{#each votes}}
    <li>{{@key}}: {{this}}</li>
  {{/each}}
</ul>

<a href="/form">Vote again</a> |
<a href="/clear">Clear my votes</a>
```

When `#each` loops over an object, `{{@key}}` is the key (the animal) and `{{this}}` is the value (the count).

## Step 6 – Test it

1. Restart the server: **Ctrl+C**, then `npm start`.
2. Go to `/form` and vote several times for different animals. Each count goes up by 1 when you vote for it.
3. Look at the `votes` cookie in DevTools (see the next section).
4. Click **Clear my votes** and the counts start over at 0.

## Viewing the cookie in your browser

![The votes cookie in the Application tab of Edge DevTools](assets/devtools-cookies.png)

**Chrome or Edge**

1. Open your app and vote at least once.
2. Open DevTools: **F12**, **Ctrl+Shift+I** (Windows), or **Cmd+Option+I** (Mac).
3. Click the **Application** tab at the top. In Edge, if you don't see it, click **+** (More tools) and choose **Application**.
4. In the left sidebar, open **Storage → Cookies**, then click your Codespace address (`https://<codespace-name>-3000.app.github.dev`).
5. Click the **votes** row. Check **Show URL-decoded** at the bottom to see the readable value.

**Firefox:** the steps are the same, except the tab is called **Storage**.

**Safari:** first turn on **Settings → Advanced → Show features for web developers**, then press **Cmd+Option+I** and go to **Storage → Cookies**.

**Reading the screenshot**

- The page on the left shows `narwhal: 3, penguin: 1, seal: 0`, and the cookie value at the bottom shows the same counts: `j:{"narwhal":3,"penguin":1,"seal":0}`. The `j:` means it's saved as JSON.
- Without **Show URL-decoded**, the value looks scrambled (`j%3A%7B%22narwhal%22...`). That's the same data, URL-encoded.
- The **Expires** column shows a date one week out, set by `maxAge`.
- The other two cookies (`.Tunnels.Relay...` and `tunnel_phishing_protection`) belong to Codespaces, not your app. You can ignore them.

**Try this:** double-click the value, change a number, and vote again. The server trusts whatever the cookie says, which is why cookies shouldn't hold anything important. Select the cookie and press **Delete** to reset the votes without using `/clear`.

## Bonus – Clearing votes with a DELETE route

Right now `/clear` is a `GET` route. It works, but **GET requests should only read data, never change it**. A GET that changes data can be triggered by accident, for example when a browser preloads a link. Deleting the votes is a change, so a `DELETE` route is a better fit.

The catch: **HTML links and forms can only send `GET` and `POST`.** To send a DELETE, the browser needs JavaScript and `fetch()`.

### Step 1 – Change the route in `app.js`

Replace `app.get("/clear", ...)` with:

```js
app.delete("/clear", (req, res) => {
  res.clearCookie("votes");
  res.send("Votes cleared");
});
```

This route sends a message instead of redirecting, because `fetch()` doesn't move the browser to a new page.

### Step 2 – Swap the link for a button in `views/response.hbs`

Replace the **Clear my votes** link with:

```html
<button id="clearBtn">Clear my votes</button>

<script>
  let clearBtn = document.getElementById("clearBtn");

  clearBtn.addEventListener("click", function () {
    fetch("/clear", { method: "DELETE" })
      .then(function () {
        window.location.href = "/form";
      });
  });
</script>
```

1. When the button is clicked, `fetch()` sends a **DELETE** request to `/clear`.
2. The server's response deletes the `votes` cookie.
3. `.then(...)` runs after the server answers and sends the browser back to `/form`.

### Where does `res.send("Votes cleared")` go?

With a link or a form, the browser shows the server's response automatically. With `fetch()`, **the response comes back to your JavaScript, not to the page**. The browser only shows it if your code puts it there.

In the version above, the response arrives but is never read. `.then(function () { ... })` has no parameter, and `window.location.href` loads a new page right away. That's why you never see "Votes cleared."

To show the response instead, read it and put it on the page:

```js
// Old: ignore the response, go somewhere else
fetch("/clear", { method: "DELETE" })
  .then(function () {
    window.location.href = "/form";
  });

// New: read the response and show it on this page
fetch("/clear", { method: "DELETE" })
  .then(function (response) {
    return response.text();
  })
  .then(function (text) {
    message.innerHTML = text;
  });
```

- The first `.then` gets the `response` object. `response.text()` reads what the server sent, but the text isn't ready right away, so it returns a promise.
- The second `.then` waits for that text and puts it inside `<div id="message"></div>`.
- Writing `message.innerHTML = response` directly shows `[object Response]`, because `response` is an object, not the text.

To try the new version, replace the button and script in `views/response.hbs` with:

```html
<button id="clearBtn">Clear my votes</button>
<div id="message"></div>

<script>
  let clearBtn = document.getElementById("clearBtn");
  let message = document.getElementById("message");

  clearBtn.addEventListener("click", function () {
    fetch("/clear", { method: "DELETE" })
      .then(function (response) {
        return response.text();
      })
      .then(function (text) {
        message.innerHTML = text;
      });
  });
</script>
```

Then change the route so its response includes a link back:

```js
app.delete("/clear", (req, res) => {
  res.clearCookie("votes");
  res.send("Votes cleared. <a href='/form'>Back to form</a>");
});
```

Click **Clear my votes** and the message appears under the button. The vote totals stay on screen until you reload the page, even though the cookie is already gone.

### Step 3 – Test it

1. Restart the server, vote a few times, then click **Clear my votes**.
2. In DevTools, open the **Network** tab and click the `clear` request. It shows **Request Method: DELETE**.
3. Check **Application → Cookies**. The `votes` cookie is gone.
4. Type `/clear` in the address bar and you'll get `Cannot GET /clear`. That's expected, because typing a URL always sends a GET, and there's no GET route for `/clear` anymore.

### HTTP methods so far

| Method | Purpose | In this app |
| --- | --- | --- |
| `GET` | Read or show something | `app.get("/form")` shows the form |
| `POST` | Send new data | `app.post("/form")` adds a vote |
| `DELETE` | Remove something | `app.delete("/clear")` deletes the cookie |

## Cookie troubleshooting

| Problem | Fix |
| --- | --- |
| `req.cookies` is `undefined` | Add `app.use(cookieParser())` above the routes |
| `Cannot find module 'cookie-parser'` | Run `npm install cookie-parser` in the project folder |
| A count shows `NaN` | The animal wasn't in `votes` yet. Make sure step 3 of the route is there, then click **Clear my votes**. |
| Counts never go past 1 | Make sure you call `res.cookie(...)` **before** `res.render(...)` |
| Votes from another browser don't show | That's expected. Each browser keeps its own cookies. |

> **Cookies live in the browser, not on the server.** Each student sees only their own vote counts, and users can see and edit cookies. Don't store passwords or anything private in one.


# express - supabase - prisma - Favorite Color

### https://github.com/zevenrodriguez/FF-Express-Supabase

A small Express app that saves people's favorite colors to a **Supabase** Postgres database using **Prisma**, then shows the results on a dashboard:

- a **form** with a name and a rainbow color dropdown
- a **bar chart** (Chart.js) counting each color
- a **p5.js rainbow** whose bands get thicker as more people pick that color
- a **list of people** with a Delete button for each one

---

## Quick Start

### 1. Get your database connection string

1. In your Supabase project, click **Connect** at the top of the dashboard.
2. Copy the **Session pooler** connection string (port **5432**).
3. Replace `[YOUR-PASSWORD]` with your database password.

> Use a password with only letters and numbers. Special characters break the connection string.

### 2. Create your `.env` file

Copy `.env.example` to a new file named `.env` and paste your string:

```
DATABASE_URL="postgresql://postgres.abcdefgh:MyPassword123@aws-0-us-east-1.pooler.supabase.com:5432/postgres"
```

> `.env` is in `.gitignore`. **Never commit it to GitHub**, because it contains your password.

### 3. Install, create the table, and run

```bash
npm install
npx prisma migrate dev --name init
npm start
```

Open http://localhost:3000 and add a few colors, then click **Dashboard**.

---

## Project Structure

```
expresssupaprisma/
├── app.js               # Database connection, Express app, and all the routes
├── prisma/
│   ├── schema.prisma    # The Person model (your table)
│   └── migrations/      # Created by "prisma migrate dev" - commit this folder
├── prisma.config.js     # Tells the Prisma CLI where the schema + database are
├── views/
│   ├── index.hbs        # The form
│   ├── dashboard.hbs    # Chart + rainbow + people list
│   ├── layout.hbs       # Page wrapper used by every view
│   └── partials/        # Header (nav links) and footer
├── public/stylesheets/style.css
├── .env.example         # Template for your .env file
└── package.json
```

---

## Connecting to the Database: top of `app.js`

```javascript
require('dotenv').config(); // loads DATABASE_URL from the .env file
const { PrismaClient } = require('@prisma/client');
const { PrismaPg } = require('@prisma/adapter-pg');

const adapter = new PrismaPg({ connectionString: process.env.DATABASE_URL });
const prisma = new PrismaClient({ adapter });
```

After this, every route can use `prisma.person` to work with the `Person` table.

---

## The Model: `prisma/schema.prisma`

```prisma
model Person {
  id        Int      @id @default(autoincrement())
  name      String
  color     String
  createdAt DateTime @default(now())
}
```

- `@id @default(autoincrement())`: each person gets an id automatically (1, 2, 3...)
- `String`: required text
- `@default(now())`: the date and time is filled in when the row is created

**Changed the model?** Run `npx prisma migrate dev --name describe-your-change` to update the table.

---

## The Routes: `app.js`

| Route | What it does |
|---|---|
| `GET /` | Shows the form |
| `POST /` | Saves a person, then redirects to the dashboard |
| `GET /dashboard` | Gets everyone, counts the colors, and shows the dashboard |
| `POST /people/:id/delete` | Deletes one person, then redirects to the dashboard |

### Saving a person

```javascript
await prisma.person.create({
  data: { name: name, color: color }
});
```

### Getting everyone

```javascript
const people = await prisma.person.findMany({
  orderBy: { createdAt: 'desc' }   // newest first
});
```

### Counting each color

A loop inside a loop: for each rainbow color, count the people who picked it.

```javascript
const counts = [];
for (let color of COLORS) {
  let count = 0;
  for (let person of people) {
    if (person.color === color) {
      count = count + 1;
    }
  }
  counts.push({ color: color, count: count });
}
// [{ color: 'red', count: 3 }, { color: 'orange', count: 0 }, ...]
```

### Deleting a person

```javascript
await prisma.person.deleteMany({
  where: { id: Number(req.params.id) }
});
```

> Values from the URL (`req.params.id`) are **strings**. Prisma needs a **number** for an `Int` field, so wrap it in `Number(...)`.

The Delete button is a tiny form, because deleting should be a `POST`, not a link:

```handlebars
<form action="/people/{{this.id}}/delete" method="post">
  <button type="submit">Delete</button>
</form>
```

---

## The Dashboard: `views/dashboard.hbs`

### Passing data from Express to the browser

The route turns the counts into text with `JSON.stringify`:

```javascript
res.render('dashboard', { countsJSON: JSON.stringify(counts) });
```

The template drops that text into a `<script>`. Triple braces `{{{ }}}` print it as-is:

```javascript
let colorData = {{{countsJSON}}};
```

### Bar chart (Chart.js)

```javascript
new Chart(document.getElementById('barChart'), {
  type: 'bar',
  data: {
    labels: colors,                       // ['red', 'orange', ...]
    datasets: [{ data: counts, backgroundColor: colors }]
  }
});
```

### Rainbow (p5.js)

Each color is an `arc` (half circle). The most popular color gets the thickest band (34px), and a color with no votes is a thin 4px line. Each band starts inside the one before it.

```javascript
let radius = 290; // outside edge of the rainbow

for (let band of colorData) {
  let thickness = 4 + (band.count / maxCount) * 30;

  stroke(band.color);
  strokeWeight(thickness);

  let diameter = (radius - thickness / 2) * 2;
  arc(width / 2, height, diameter, diameter, PI, TWO_PI);

  radius = radius - thickness; // move inward for the next band
}
```

- `arc(x, y, w, h, start, stop)`: `PI` to `TWO_PI` draws the top half of a circle
- The stroke is centered on the arc line, so the code moves in by half the thickness to keep the bands from overlapping.

---

## Deploying to Render

1. Push to GitHub. Make sure `.env` is **not** in the repo and `prisma/migrations/` **is**.
2. In Render, create a **Web Service** from your repo:
   - **Build Command:** `npm install && npx prisma migrate deploy`
   - **Start Command:** `npm start`
3. Under **Environment**, add `DATABASE_URL` with your Supabase connection string.

---

## Troubleshooting

- **`Can't reach database server`**: free Supabase projects pause after a week without activity. Open the Supabase dashboard and click **Restore**.
- **`password authentication failed`**: check the password in `DATABASE_URL`, and make sure the `[` `]` brackets were removed.
- **Chart or rainbow doesn't show**: open the browser console (F12) and look for errors.
- **Installing Prisma yourself?** Use version 7: `npm install prisma@7 @prisma/client@7 @prisma/adapter-pg@7`.

---

## Try It Yourself

- Add an `age` field to the model and the form
- Show the percentage for each color on the dashboard
- Use `mouseX` in the p5 sketch to animate the rainbow
- Add an **Edit** button that changes a person's color


## Deploying with Render.com

### Prerequisites

- Sign up for Render.com
- Create a Project 
- Create a Web Service
![Create a Web Service](image/webservice.png)
- Add Git Provider
- Setup Web Service 
![Web Service Setup](webservicesetup.png)
- Add env Database Varialbe
-- Copy your env Database Variable
![Add your Env Variable](env.png)
- Deploy Web Service




<!-- 
Your app should already be using Sequelize. These steps migrate it from SQLite to PostgreSQL and deploy to Render.

### Step 1 — Update Dependencies

```bash
npm install pg pg-hstore dotenv
npm uninstall sqlite3
```

### Step 2 — Add `.env` to `.gitignore`

```
node_modules
.env
```

> ⚠️ **Never commit your `.env` file** — it contains your database credentials.

### Step 3 — Create `.env` File

```
DATABASE_URL=<your external database URL from Render dashboard>
```

### Step 4 — Update `app.js`

Add as the **very first line**:
```javascript
require('dotenv').config();
```

Replace your Sequelize connection block with:
```javascript
const sequelize = new Sequelize(process.env.DATABASE_URL, {
  dialect: 'postgres',
  dialectOptions: {
    ssl: {
      require: true,
      rejectUnauthorized: false
    }
  },
  logging: false
});
```

### Step 5 — Create PostgreSQL Database on Render

1. Log into [render.com](https://render.com)
2. Click **New → PostgreSQL**
3. Give it a name and click **Create Database**
4. Copy the **External Database URL** → paste into your local `.env` file
5. Copy the **Internal Database URL** → you'll need it in Step 6

### Step 6 — Deploy Your Web Service

1. Click **New → Web Service**
2. Connect your GitHub repository
3. Set the configuration:

| Setting | Value |
|---------|-------|
| Build Command | `npm install` |
| Start Command | `npm start` |

4. Under **Environment Variables**, add:

| Key | Value |
|-----|-------|
| `DATABASE_URL` | Internal Database URL from Step 5 |

5. Click **Deploy**

### Deployment Summary

| | Local Dev | Render (Production) |
|-|-----------|---------------------|
| **Database URL source** | `.env` file | Render Environment Variable |
| **Which URL to use** | External URL | Internal URL |
| **SSL** | Required | Required |

> 💡 If you get `ERR_CONNECTION_RESET` on Render, make sure your app is listening on `process.env.PORT` and binding to `0.0.0.0`.

--- -->

*Course Notes — Front End Fundamentals · University of Miami · Department of Interactive Media*
