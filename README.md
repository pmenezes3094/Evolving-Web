# Evolving-Web
Q&amp;A for Evolving Web Job Application


# Evolving Web Developer Assessment

**Priya Menezes**

---

## 1. Code sample

> We're interested in understanding how you code and what drives your decisions while coding. To understand this, could you send us a short snippet of code (100 to 500 lines) that you wrote with your explanations of what it does or solves and why you decided to code it this way. You can put them in a GitHub Gist, GitHub repository or PasteBin.

### Modlux Interiors WordPress homepage template

[Modlux homepage template](https://pastebin.com/dsMjzJwm)

I’ve pasted the Wordpress front-page code written for the Modlux webpage which gives potential clients a feel for the studio’s work, helps them find the right design service, and gives them a place to book a consultation. We wanted the studio to be able to keep that page current as its work changes. When a new project is ready to feature, someone on the team can replace the photo, title, and link in WordPress without asking a developer to edit the template.

I started with the design in Figma and then built the page in HTML and CSS. That let me work out the layout on desktop and mobile before connecting it to WordPress. Once the layout was ready, I converted the HTML into a WordPress template. I kept the structure I had already built and replaced the hard-coded headings, photos, and links with editable settings.

I used descriptive names so another developer could take over the code if I had to switch tasks. For example, `$service_destination` is where a visitor goes when they click a service link, and `$service_preview_image_url` is the photo they see when they hover over it or reach it with the Tab key. Naming each value for what it does makes it easier to tell which one to change. I also marked the start and end of each section so someone working on the code can find the relevant code quickly.

---

## 2. Documentation examples

> Documentation and sustainable code are things that are very important at Evolving Web. Can you help us assess this by sending us links to examples of documentation you've written? For example README files, tutorials, project overview, code documentation, etc. You can put them in a Github Gist, PasteBin or a Google Doc.

- [Project Abundance](https://pastebin.com/9Vmnt8H1)
- [Priya Menezes on LearnDigital](https://learndigital.dev/students/priya-menezes/)
- [Image-Fallback](https://pastebin.com/zJVaYeh6)
- I’ve created a quite a couple, flow charts of algorithms however, due to the nature of certain projects, I couldn’t make them publicly available.

---

## 3. Websites and my role

> Could you please provide us some example of website you have built or participated? Could you please explain your role?

My role has primarily involved UI/UX design and front-end development for SaaS products, business websites, and e-commerce platforms.

I have been responsible for designing user interfaces, improving user experiences, and developing websites using WordPress and Shopify. I have also used HTML, CSS, and JavaScript to build functional front-end prototypes for clients to review and approve before final development.

I have handled projects independently from initial design through development, launch, and maintenance, while also working with business analysts, designers, developers, and other stakeholders in collaborative environments.

My responsibilities have also included developing custom WordPress plugins, maintaining existing websites, implementing design and content changes, troubleshooting issues, and improving website performance and usability.

### Project Examples

Below are some of the projects I have worked on professionally. My involvement has included UI/UX design, front-end development, and website implementation.

- [Modlux Interiors](https://modlux.ca/)
- [Porter’s Furniture](https://portersfurniture.ca/)
- [Wired Electrical](https://wiredelectrical.ca/)
- [Quadra Real Estate](https://quadrarealestate.ca/)
- [Qorvo](https://www.qorvo.com/)
- [WestWave Capital](https://www.westwavecapital.com/)
- [Binarly](https://www.binarly.io/)

---

## 4. Custom WordPress plugins

> Could you please tell us about your experience in developing custom WordPress plugins?

I've developed a few private WordPress plugins to support pre-launch, post-launch and ongoing website maintenance requirements.

Some examples include:

- **Coming Soon / Pre-launch Countdown:** Displays a countdown timer for websites that are being prepared for launch.
- **Broken Link Scanner:** Scans website links and helps identify broken URLs.
- **Image Fallback Colour:** Allows website administrators to set a fallback background colour for broken or missing images without unnecessarily affecting the existing layout.
- **Website Maintenance Reminder:** Helps track routine website maintenance tasks and reminds administrators when they are due.

I prefer developing small, purpose-specific plugins based on individual requirements rather than building a single plugin with too many features that may never be used. I try to keep the code simple, use native WordPress functionality wherever possible, avoid unnecessary dependencies and make the plugins easy to configure and maintain.

---

## 5. A challenging technical problem

> Evolving Web prides itself in not only having strong technical solutions but also in ensuring that we find the best solution for the given context. We'd love to hear from you about a tough technical problem or client requirement and how you solved it.

One of the more technically challenging projects I worked on was an office capacity planning application. The client had around seven office locations, each with multiple facilities, floors, bays and individual seats. The application allowed employees to select seats through an interactive floor plan or list view, while project managers could allocate seats for their teams.

The main challenge was developing the capacity planning logic. A simple allocation based on seat availability wasn't enough because different projects had different requirements. Some needed private spaces, certain projects couldn't share the same floor, teams needed to sit together, and others required access to nearby meeting rooms. The system also needed to consider alternative layouts, such as removing partitions to accommodate larger teams.

I worked with the engineering team on structuring the data, defining the rules and developing the approach for the planning algorithm. I broke the problem down into three parts:

### 1. Data structure and integration

I identified the data required from different systems, including project management, HR, facilities management and seat inventory. This involved understanding the relationships between projects, employees, locations, available seats and existing allocations, as well as how this information would be made available through APIs.

### 2. Defining and prioritizing rules

Rather than treating every client requirement as mandatory, I helped separate the requirements into hard constraints and preferences. For example, incompatible projects could not occupy the same floor, while proximity to a meeting room was a preference. This gave the planning logic more flexibility without compromising mandatory business requirements.

### 3. Breaking down the allocation logic

Instead of trying to solve the entire allocation problem at once, we broke it into smaller stages:

- Identify suitable office locations and floors.
- Check available capacity and existing allocations.
- Validate project compatibility and privacy requirements.
- Group employees based on their project teams.
- Evaluate suitable seating arrangements.
- Consider alternative layouts when the existing configuration could not meet the requirements.

Breaking the problem down this way made it easier to understand dependencies, identify conflicting requirements and define scenarios for the engineering team. It also made the individual stages easier to evaluate and refine without having to reconsider the entire planning process.

The outcome of my contribution was a more structured set of data requirements, allocation rules and planning logic for the engineering team to implement. The algorithm was still under development when I left the organization, so I wasn't involved in its final implementation.

This experience influenced how I approach technical problems today. I prefer to understand the client's actual requirements, evaluate the available options and break complex problems into smaller, manageable parts before starting development. I believe the best technical solution is not necessarily the most complex one, but one that meets the client's requirements while remaining practical to implement, maintain and extend.

---

## 6. A challenging client situation

> To help us understand your interpersonal skills, can you tell us about a challenging interpersonal (client or co-worker) situation you encountered and how you resolved it?

I once worked on a project for a concrete truck dispatching company. The client was keen to get the solution moving and was worried we wouldn’t be able to finish before the holidays.

They had a good idea of what they wanted the system to do, but they hadn’t finalized its inputs. They were still figuring out what data their APIs could supply and how information from the three different tools they used would come together.

We had enough information to start on the inputs and expected outputs we already understood, as well as the screens, layouts, and user flows. I suggested moving ahead with that work and explained why the core algorithm needed to wait. Every new input or data point could change the logic and require significant rework.

I understood their concern about the deadline, so I walked them through what we could accomplish in the meantime and how it would keep the project moving. That helped set clearer expectations and gave the client confidence that we were making progress. It reinforced the importance of listening to a client’s concerns, explaining the constraints clearly, and offering a practical way forward.

---

## 7. How I use AI

> How do you use AI in your day-to-day development work? Which AI tools do you use, and how has AI changed the way you approach coding or problem-solving?

I started my career in UI/UX design and gradually moved into HTML, CSS, JavaScript, and WordPress development. Initially, I relied heavily on Google, Stack Overflow, and CodePen for snippets, ideas, and solutions. As AI became more accessible, I started using it to write snippets and smaller chunks of code based on ideas and plans I already had.

Today, I primarily use ChatGPT, Claude, and AI tools within VS Code. I usually start with a prototype or clear plan, define the logic and project structure, and create a basic template before using AI to fill in pieces. I also use it to clean up comments, improve existing solutions, generate larger chunks of code, and write website content. I keep the generated code within a scope I can understand, debug, and maintain myself.

I use AI to build my plugins as well

I’ve recently started using AI more for code reviews and testing. It helps me identify issues, consider improvements, and critique an algorithm before I start implementing it.

I prefer to stay involved in how a page is built. Using AI to generate a whole page from a single prompt can be useful for prototyping and exploring ideas. The back-and-forth can also become hard to manage when changes pile up.

AI no doubt is helping me experiment, learn, solve problems, and deliver work faster while staying involved in the decisions that shape the result.

---

## 8. Montreal business hours

> If hired, would you be able to work during Montreal business hours, 9am to 5pm EST? If not, what is the maximum overlap you could offer?

Yes. I can work the full 9 a.m. to 5 p.m. Montreal schedule.
