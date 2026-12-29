# Achintya Mishra — Portfolio

**[Visit my portfolio on Render](https://achintya-portfolio.onrender.com)** · [View my résumé](https://achintya-portfolio.onrender.com/Achintya_Mishra_Resume.pdf) · [GitHub profile](https://github.com/AchintyaMishra10)

I’m Achintya Mishra, a full-stack developer based in Bengaluru, India. I study Computer Science and Business Systems at Dayananda Sagar College of Engineering. My interests span frontend development, backend APIs and practical applications of artificial intelligence.

This repository contains my personal portfolio website. It brings together my technical skills, internship experience, education, certifications and contact information on a single page. The site gives visitors a quick introduction, while this README explains how the page works and connects the skills listed there to examples from my projects.

## A quick tour

If you have a minute, start with [Expertise](https://achintya-portfolio.onrender.com/#expertise) and open the areas relevant to your work. The [Journey](https://achintya-portfolio.onrender.com/#journey) section places those skills alongside my internship and education. My résumé is available as a PDF for anyone who prefers a document they can save or share.

| Section | What you’ll find |
| --- | --- |
| [About](https://achintya-portfolio.onrender.com/#about) | My background, current degree and interest in building complete web applications |
| [Expertise](https://achintya-portfolio.onrender.com/#expertise) | Expandable groups covering frontend, backend, programming and development tools |
| [Projects](https://achintya-portfolio.onrender.com/#projects) | Two interactive demos and a direct link to public chatbot source |
| [Journey](https://achintya-portfolio.onrender.com/#journey) | Internship experience, academic milestones and AI certificates |
| [Contact](https://achintya-portfolio.onrender.com/#contact) | Direct links to email, phone, GitHub and my résumé |

Each section has its own link. Someone reviewing my experience can go directly to the timeline, while someone interested in a collaboration can open the contact section from the same page.

## Selected projects

The following demos show different parts of my development work. Each one gives you a specific interaction to try, so you can see how the interface responds to a decision.

### [Ruduro](https://ruduro.onrender.com) · Global investing simulator

Ruduro explores how a single investment account can represent holdings across different markets and currencies. The interface connects a searchable exchange directory, stock charts, watchlists, cash wallets and portfolio summaries. Transactions use virtual funds.

One useful walkthrough starts with a company listed outside the currency you currently hold. Review the conversion, confirm a simulated purchase and check how the transaction appears in your activity history. Then compare the original purchase currency with the currency selected for the portfolio summary.

The distinction between those two values matters. Changing a display preference should leave the underlying cash balance alone. A confirmed conversion, on the other hand, needs to update both wallets and create a record of the exchange.

### [Zenish Room Studio](https://zenish-room-studio.onrender.com) · Interactive interior design

Zenish brings together photographic room editing, floor planning, 3D navigation and cost estimation. A visitor can choose a furnished room, adjust its materials, move furniture and explore the result from another viewpoint.

Try moving a chair in the overhead plan, then switch to the 3D room. Both views describe the same arrangement. Open the budget estimator and change a finish level to see how a design decision affects the illustrative total.

This project shows how a visual interface can connect several representations of the same information. The floor plan needs dimensions and positions, the 3D scene needs geometry and lighting, and the estimate needs quantities and rates. The visitor should be able to move between those views without rebuilding the room.

[Explore the Zenish repository](https://github.com/AchintyaMishra10/Interior-Designing-)

### [Winkol](https://winkol.onrender.com) · Regional storefront prototype

Winkol is a Karnataka catalogue and simulated checkout experience. It combines product search, category filters, pack sizes, reference prices, PIN-code coverage and cart controls. The site processes no payments and arranges no deliveries.

For a short demonstration, choose Snacks, add an item and change its quantity. Try checkout before selecting a location, then check the sample Bengaluru PIN code `560001`. The cart keeps its contents while you complete the missing step.

The project also handles incomplete pricing data. When a selected product has no available price, the cart identifies the omission instead of silently assigning a value of zero. This small detail makes the estimate easier to interpret.

[Explore the Winkol repository](https://github.com/AchintyaMishra10/Winkol)

### [Mishirji Ka Bot](https://github.com/AchintyaMishra10/AI-Chatbot) · Cross-platform chat

My chatbot project uses React Native and Expo to bring a conversation interface to mobile and web. It supports a sample-reply mode and a live mode backed by a server-side API. The repository documents how the two modes behave and how the app handles incomplete replies, timeouts and retries.

A useful part of the implementation is the separation between conversations. Switching modes starts a new thread, which keeps the scripted demonstration separate from the messages sent to a provider.

## Technical background

The portfolio groups my skills into four areas. Each group expands independently, so a visitor interested in backend development can open that section without scrolling through every technology first.

**Frontend development.** I work with HTML, CSS, JavaScript, React and Bootstrap. The portfolio itself uses standard HTML elements for navigation and expandable content. In larger projects such as Ruduro, React components organize interfaces that respond to changing application state.

**Backend development and APIs.** My toolkit includes Node.js, Python, Django and REST APIs. Winkol provides a compact example of how the browser and server divide responsibilities. The browser displays the cart, while the server checks product identifiers, quantities and location coverage before returning a demo confirmation.

**Programming foundations.** My academic work includes C, C++, Java, Python, data structures, object-oriented programming and operating systems. These subjects connect to everyday development decisions, from looking up an item by identifier to organizing related data and handling a request that finishes after a user has moved on.

**Tools and workflow.** I use Git, GitHub and Visual Studio Code. The public demos linked above make the projects easy to explore, while the available source repositories provide details about implementation, testing and project structure.

## Education and experience

I began studying Computer Science and Business Systems at Dayananda Sagar College of Engineering in Bengaluru in 2024. The portfolio also records my earlier education at Mount Assisi School in Bhagalpur, Bihar, including my Class 10 and Class 12 milestones.

My experience at Jyesta Corporate Entity in Bengaluru included training in artificial intelligence principles, machine-learning workflows and hands-on implementation. The Journey section brings the internship and related training certificates together so readers can see the progression from coursework to applied work.

## How the website is built

The portfolio is a static website. The browser receives the page content directly as HTML, with a stylesheet for presentation and a small JavaScript file for the mobile navigation. The core content, résumé links and contact options are part of the document itself.

| File | Responsibility |
| --- | --- |
| [index.html](index.html) | Page sections, headings, navigation, experience entries and contact links |
| [style.css](style.css) | Typography, colour palette, spacing, responsive layouts and focus styles |
| [script.js](script.js) | Mobile menu state, link selection and Escape-key behavior |
| [portrait.jpg](portrait.jpg) | Source portrait displayed in the introduction |
| [Achintya_Mishra_Resume.pdf](Achintya_Mishra_Resume.pdf) | Résumé opened by the main calls to action |
| [render.yaml](render.yaml) | Static hosting settings and the list of files included in the Render build |

### Visual design

The page uses a charcoal background, warm off-white text and a light green accent. Space Grotesk gives the large headings a distinctive shape, while DM Sans carries the smaller text. Thin dividing lines separate the numbered sections and help maintain a consistent reading order.

Large type scales with the viewport using CSS `clamp()`. Minimum and maximum sizes keep the headings within a controlled range. Separate layout rules accommodate small screens and wide desktop displays. The portrait uses a cropped frame so it can adapt to the space around the introduction.

### Navigation and accessibility

The first keyboard-accessible link is a skip link that moves directly to the About section. Links, buttons and expandable headings have visible keyboard focus styles. Visitors who prefer reduced motion get immediate scrolling between sections.

On small screens, the menu button reports whether the navigation is expanded. Selecting a link closes the menu. Pressing Escape also closes it and returns focus to the button, making it easier to continue navigating with a keyboard.

The Expertise groups use native HTML disclosure controls. Frontend development starts expanded, and visitors can open the other groups independently. This interaction works through the browser’s built-in controls.

### Publishing and résumé access

The Render configuration publishes the files listed in its build command from the main branch. Keeping the résumé at a stable address means that the introduction, About section and contact area can all point to the same PDF. If the document changes, replacing that file preserves the links people have already saved.

The page also links directly to GitHub. Visitors can move from a short description of my experience to a repository, inspect its code and open the corresponding demo without creating a portfolio account.

## Contact

For internship opportunities, project feedback or collaboration, use the [contact section](https://achintya-portfolio.onrender.com/#contact). The email and phone links open the corresponding application on your device. You can also [browse my GitHub repositories](https://github.com/AchintyaMishra10?tab=repositories) or [open my résumé directly](https://achintya-portfolio.onrender.com/Achintya_Mishra_Resume.pdf).
