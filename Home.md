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

## Quick Start

To run this application:

```bash
npm install
npm start
```

The server will start on port 3000 (or the port specified in your environment).

---

## Overview

This application is a Node.js web application using:
- **Express**: Web framework for Node.js
- **Sequelize**: ORM (Object-Relational Mapping) for database operations
- **SQLite**: Lightweight database
- **Handlebars (HBS)**: Templating engine

---

## Application Setup (`app.js`)

### 1. **Dependencies**

```javascript
var createError = require('http-errors');
var express = require('express');
var path = require('path');
var cookieParser = require('cookie-parser');
var logger = require('morgan');
var hbs = require('hbs');
const fs = require('fs');
const { Sequelize } = require('sequelize');
const { DataTypes } = require('sequelize');
```

**Key Dependencies:**
- `express`: Web framework for Node.js
- `sequelize`: ORM (Object-Relational Mapping) for database operations
- `hbs`: Handlebars templating engine
- `morgan`: HTTP request logger
- `fs`: File system module for directory operations

---

### 2. **Express Application Configuration**

```javascript
var app = express();

// View engine setup
app.set('views', path.join(__dirname, 'views'));
app.set('view engine', 'hbs');

// Middleware
app.use(logger('dev'));
app.use(express.json());
app.use(express.urlencoded({ extended: false }));
app.use(cookieParser());
app.use(express.static(path.join(__dirname, 'public')));

// Registering Partials
hbs.registerPartials(path.join(__dirname, 'views', 'partials'))
hbs.registerPartial('partial_name', 'partial value');
```

**Middleware Explanation:**
- `logger('dev')`: Logs HTTP requests to the console
- `express.json()`: Parses incoming JSON payloads
- `express.urlencoded({ extended: false })`: Parses URL-encoded form data
- `cookieParser()`: Parses cookies in requests
- `express.static()`: Serves static files from the `public` directory

---

### 3. **Database Setup (Sequelize + SQLite)**

```javascript
// Setup database
const dataDirectory = path.join(__dirname, 'data');
const storage = path.join(dataDirectory, 'database.sqlite');

// Ensure the data directory exists
fs.mkdirSync(dataDirectory, { recursive: true });

const sequelize = new Sequelize({
  dialect: 'sqlite',
  storage,
  logging: false
});

// Define the Task model
const Task = sequelize.define('Task', {
  name: { type: DataTypes.STRING, allowNull: false },
  description: { type: DataTypes.TEXT }
});

// Sync database (creates tables if they don't exist)
async function syncDB() {
  await sequelize.sync();
}

syncDB().catch(console.error);
```

**Database Configuration Breakdown:**

1. **Storage Location**: Creates a `data` directory and stores `database.sqlite` file inside it
2. **Sequelize Instance**: 
   - `dialect: 'sqlite'`: Uses SQLite database
   - `storage`: Path to the database file
   - `logging: false`: Disables SQL query logging

3. **Task Model Definition**:
   - `name`: String field, required (cannot be null)
   - `description`: Text field, optional
   - Sequelize automatically adds `id`, `createdAt`, and `updatedAt` fields

4. **Database Synchronization**: 
   - `sequelize.sync()` creates tables in the database if they don't exist
   - Called on application startup

---

## Route for Creating Database Entries

### The `/addtask` Route (Complete Flow)

This route demonstrates the complete pattern for creating database entries in your application.

#### **GET Route - Display Form**

```javascript
app.get('/addtask', function(req, res, next) {
  res.render('addtask', { title: 'Add Task' });
});
```

**Purpose**: Renders the HTML form where users can input task data

**Flow**:
1. User navigates to `/addtask`
2. Server renders the `addtask.hbs` template
3. Template displays a form with `name` and `description` fields

---

#### **POST Route - Create Database Entry**

```javascript
app.post('/addtask', async function(req, res, next) {
  try {
    const created = await Task.create({
      name: req.body.name, 
      description: req.body.description
    });
    res.json(created);
  } catch(err) {
    next(err);
  }
});
```

**Purpose**: Receives form data and creates a new Task entry in the database

**Detailed Breakdown**:

1. **Async Function**: Uses `async/await` for asynchronous database operations

2. **Try-Catch Block**: Handles errors gracefully
   - Success: Returns created task as JSON
   - Failure: Passes error to Express error handler

3. **`Task.create()`**: Sequelize method that:
   - Creates a new Task record
   - Inserts it into the database
   - Returns the created object with auto-generated `id`, `createdAt`, `updatedAt`

4. **Request Body Access**: 
   - `req.body.name`: Gets the `name` field from the form
   - `req.body.description`: Gets the `description` field from the form
   - Enabled by `express.urlencoded()` middleware

5. **Response**: 
   - `res.json(created)`: Sends the created task object as JSON response
   - Includes all fields: `id`, `name`, `description`, `createdAt`, `updatedAt`

---

### The HTML Form (addtask.hbs)

```handlebars
<h1>{{title}}</h1>
<form action="/addtask" method="post">
  <label for="task">Task:</label>
  <input type="text" id="name" name="name" required>
  <label for="description">Description:</label>
  <input type="text" id="name" name="description" required>
  
  <button type="submit">Submit</button>
</form>
```

**Form Attributes**:
- `action="/addtask"`: Submits to the POST `/addtask` route
- `method="post"`: Uses HTTP POST method
- `name="name"` and `name="description"`: Field names that become `req.body.name` and `req.body.description`

---

## Complete Data Flow Diagram

```
User Browser                Express Server              Database
     |                            |                         |
     |--GET /addtask----------->  |                         |
     |                            |                         |
     |<--Render addtask.hbs----   |                         |
     |  (HTML form)               |                         |
     |                            |                         |
     |--POST /addtask-----------> |                         |
     |  (name, description)       |                         |
     |                            |--Task.create()--------> |
     |                            |                         |
     |                            |<--Created task object-- |
     |                            |   (with id, timestamps) |
     |<--JSON response-----------  |                         |
     |  (created task)            |                         |
```

---

## Error Handling

```javascript
// Error handler
app.use(function(err, req, res, next) {
  res.locals.message = err.message;
  res.locals.error = req.app.get('env') === 'development' ? err : {};
  
  res.status(err.status || 500);
  res.render('error');
});
```

**Error Handling Flow**:
- If `Task.create()` fails (e.g., validation error, database connection issue)
- `next(err)` passes the error to the error handler
- Error page is rendered with appropriate status code

---

## How to Extend This Pattern

To create new database models and routes, follow this pattern:

### 1. **Define a New Model**

```javascript
const User = sequelize.define('User', {
  username: { type: DataTypes.STRING, allowNull: false, unique: true },
  email: { type: DataTypes.STRING, allowNull: false },
  age: { type: DataTypes.INTEGER }
});
```

### 2. **Create GET Route for Form**

```javascript
app.get('/adduser', function(req, res, next) {
  res.render('adduser', { title: 'Add User' });
});
```

### 3. **Create POST Route for Database Entry**

```javascript
app.post('/adduser', async function(req, res, next) {
  try {
    const created = await User.create({
      username: req.body.username,
      email: req.body.email,
      age: req.body.age
    });
    res.json(created);
  } catch(err) {
    next(err);
  }
});
```

### 4. **Create Form Template**

```handlebars
<form action="/adduser" method="post">
  <input type="text" name="username" required>
  <input type="email" name="email" required>
  <input type="number" name="age">
  <button type="submit">Submit</button>
</form>
```

---

## Available Routes

- **`GET /`** - Home page
- **`GET /page2`** - Example page 2
- **`GET /form`** - Form example
- **`POST /form`** - Form submission handler
- **`GET /guess`** - Number guessing game
- **`POST /guess`** - Guess submission handler
- **`GET /addtask`** - Add task form
- **`POST /addtask`** - Create new task in database
- **`GET /:name`** - Dynamic route with parameter

---

## Project Structure

```
FFSpring26Express/
├── app.js                 # Main application file
├── bin/
│   └── www               # Server startup script
├── data/
│   └── database.sqlite   # SQLite database (auto-generated)
├── public/               # Static files (CSS, JS, images)
├── routes/               # Route handlers (if separated)
├── views/                # Handlebars templates
│   ├── partials/        # Reusable template partials
│   ├── addtask.hbs      # Add task form
│   ├── error.hbs        # Error page
│   └── ...
├── package.json          # Project dependencies
└── README.md            # This file
```

---

## Key Takeaways

✅ **Database Setup**: Sequelize is configured with SQLite, and models are defined with DataTypes  
✅ **Route Pattern**: GET route renders form, POST route creates database entry  
✅ **Async/Await**: All database operations use async functions  
✅ **Error Handling**: Try-catch blocks ensure graceful error handling  
✅ **Middleware**: `express.urlencoded()` enables `req.body` access for form data  
✅ **Response**: Created entries are returned as JSON with auto-generated fields

This pattern provides a solid foundation for building CRUD (Create, Read, Update, Delete) applications with Express and Sequelize!

---

## Further Development

This is your starting point! You can:
- Add more models and routes
- Implement user authentication
- Add validation and data sanitization
- Create views to display database records
- Implement update and delete operations
- Deploy to a hosting service

When you're ready, you can publish this branch to create a GitHub repository and share your work!

## Deploying with Render.com

### Prerequisites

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

---

*Course Notes — Front End Fundamentals · University of Miami · Department of Interactive Media*
