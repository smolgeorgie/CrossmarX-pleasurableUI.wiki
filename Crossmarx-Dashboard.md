# Definitions of Done

- [ ]  Je hebt je website samen ontworpen en gemaakt en de website is online gepubliceerd

- [ ]  Je hebt je proces bijgehouden van het iteratief (samen)werken in de Wiki

- [ ]  Je toont aan dat je in de bouw-, integratie- en testfase verschillende methoden en technieken hebt ingezet om samen te werken met code

- [ ]  Je hebt client-side scripting technieken gebruikt om een interface te ontwerpen en maken waar gebruikers blij van worden

# Analysing

## Workflow

![331497670-15360c96-e2ab-4fe0-9c83-ddccd919e39c](https://github.com/smolgeorgie/CrossmarX-pleasurableUI/assets/144005439/f5715722-adf9-469b-bfb2-e043f6143bfa)

## Code Conventions and Principles

To keep our project clean, consistent, and easy for everyone to understand, we've hammered out some guidelines.  Following these will make our codebase a lot smoother to navigate and work on together.

By agreeing on a blueprint (our conventions), we can build a solid, organized structure that's easy for everyone to collaborate on.

We all need to work together to keep things as uniform as possible.  This means using the same naming conventions for variables and functions, following the same indentation style, and keeping our comments clear and concise.

It might seem like a small thing, but these little details add up. Consistent code is easier to read, debug, and maintain down the line.  Plus, it saves us all a ton of time in the long run by avoiding confusion.

![IMG_9997](https://github.com/smolgeorgie/CrossmarX-pleasurableUI/assets/144005439/ab538573-091d-43ee-add6-cced0bfa55cc)


# Design

## Sketches

This board is a living document of our project's heartbeat. It keeps us aligned, motivated, and on track. We’ve made significant progress, and with this level of organization and clarity, we’re well on our way to delivering something great that fits our client expectations. 

We've been organizing our project with clear rules, roles, goals, and tasks outlined on the board. Our current focus for Planning Week 3 includes completing key routes, finalizing the dashboard, and creating stakeholder and 'Done' pages, all while leveraging our strengths and addressing our weaknesses. We're using the MoSCoW method to prioritize tasks and visual diagrams to track user flow and feature development, ensuring we stay aligned and on track for success.

![IMG_9378](https://github.com/smolgeorgie/CrossmarX-pleasurableUI/assets/144005439/6ec24bb6-b002-42f0-ac54-a2efab1ecce1)


![IMG_9996](https://github.com/smolgeorgie/CrossmarX-pleasurableUI/assets/144005439/74b69650-3dff-4d04-918a-e45f6ff59d1e)


![IMG_9997](https://github.com/smolgeorgie/CrossmarX-pleasurableUI/assets/144005439/45329500-b039-43bb-99ea-771a0ecc7316)


![IMG_9998](https://github.com/smolgeorgie/CrossmarX-pleasurableUI/assets/144005439/6024d419-e7fb-47c8-b264-7310d08dbea1)


![IMG_9999](https://github.com/smolgeorgie/CrossmarX-pleasurableUI/assets/144005439/c0f5c8f4-a06e-4755-ad06-596ec6f2aa57)


## Page sketches

![mspaint_DoAZV4uTVE](https://github.com/smolgeorgie/CrossmarX-pleasurableUI/assets/144005439/59febcee-4034-40d8-8021-9920af0552ae)

![mspaint_JrkA4FN14x](https://github.com/smolgeorgie/CrossmarX-pleasurableUI/assets/144005439/aeb82806-d784-49ad-9800-5b0c496b8a97)

![mspaint_OR83BIvjMr](https://github.com/smolgeorgie/CrossmarX-pleasurableUI/assets/144005439/148e7805-c8ad-4ca7-81e6-9d4a398d659c)


# Web building Form

## HTML

This form allows users to enter a name and a description, and then submit this information to the specified URL (/url) using the POST method.

```html

                <form action="/url" method="POST">

                    <article class="enter-name">

                        <input type="text">
                        <label for="name">Naam</label>

                    </article>

                    <article class="enter-description">

                        <input type="text">
                        <label for="description">Beschrijving</label>

                    </article>

                    <button type="submit" value="Submit"> Submit </button>

                </form>
```

## CSS animation

The CSS is designed to create an aesthetically pleasing, user-friendly form with interactive elements that enhance the user experience by making it clear which field is active and ensuring labels do not obscure the input fields. This approach often results in a cleaner, more modern interface compared to traditional static labels and input fields.

Even though it looks a bit complicated, the code ensures that the label is shown inside the text field, but when you start typing, that label shifts up above the text block, so it's not in the way. Its efficient, looks nice and is a pleasurable design choice. 

```css
.enter-name,
.enter-description {
    position: relative;
    width: 100%;
    background: #e6e6e6;
}


.enter-description {
    margin: 2em auto;
}


.enter-name input {
    color: black;
    background: none;
    padding: 0.625rem;
    border: 2px solid #020104;
    border-radius: var(--btn-radius);
    width: 100%;
    height: 5em;
}


.enter-description input {
    color: black;
    background: none;
    padding: 0.625rem;
    border: 2px solid #020104;
    border-radius: var(--btn-radius);
    width: 100%;
    height: 9em;
}




.enter-name label {
    position: absolute;
    top: 0;
    left: 0;
    transform: translate(3rem, 2.325rem);
    color: #030104;
    font-size: 23px;
    background-color: #e6e6e6;
    padding-inline: 0.25rem;
    border: 2px solid transparent;
    border-radius: var(--btn-radius);
    pointer-events: none;
    transition: transform 250ms, background-color 250ms, border-color 250ms;
}


.enter-description label {
    position: absolute;
    top: 0;
    left: 0;
    transform: translate(3rem, 3.61rem);
    color: #030104;
    font-size: 23px;
    background-color: #e6e6e6;
    padding-inline: 0.25rem;
    border: 2px solid transparent;
    border-radius: var(--btn-radius);
    pointer-events: none;
    transition: transform 250ms, background-color 250ms, border-color 250ms;
}


.enter-name:focus-within label,
:not(:has(placeholder-shown)) label {
    transform: translate(3rem);
    border-color: #030104;
}


.enter-description:focus-within label,
:not(:has(placeholder-shown)) label {
    transform: translate(3rem);
    border-color: #030104;
}


.enter-name::placeholder,
.enter-description::placeholder {
    color: transparent;
}
```

## Webpage

The focus while creating the "Add Client" function should be on both user experience and capturing essential client data. The interface must be clear and intuitive, minimizing steps and offering pre-defined fields for common information.  Additionally, the system should allow for flexibility in capturing optional details and attaching relevant files, all while offering users control over the process through clear action buttons.

![opera_Pmvegci8AH](https://github.com/smolgeorgie/CrossmarX-pleasurableUI/assets/144005439/66189a05-c1cb-4846-84dd-ab23c77a4f49)

# Web building LogIn

https://github.com/smolgeorgie/CrossmarX-pleasurableUI/assets/144005439/bd80424a-9973-443d-adf7-74ab76705e5d

## HTML

```html
        <article class="content">
            <h1> Welkom </h1>
            <p>
                Welcome to the SDG Impact Calculator! This tool will help you assess your environmental footprint and
                your positive handprint on the world. <br> <br> By understanding both your footprint and handprint, you
                can make informed choices to live more sustainably.
            </p>
            <a href="#login" class="scroll-button">
                <div class="scroll-wrap">
                    <?xml version="1.0" ?><svg viewBox="0 0 96 96" xmlns="http://www.w3.org/2000/svg">
                        <title />
                        <path
                            d="M81.8457,25.3876a6.0239,6.0239,0,0,0-8.45.7676L48,56.6257l-25.396-30.47a5.999,5.999,0,1,0-9.2114,7.6879L43.3943,69.8452a5.9969,5.9969,0,0,0,9.2114,0L82.6074,33.8431A6.0076,6.0076,0,0,0,81.8457,25.3876Z" />
                    </svg>
                </div>
            </a>
        </article>

        <section class="login" id="login">
            <h2> Login </h2>
            <form action="post">
                <label>
                    <span>Company</span>
                    <input type="text" name="company" placeholder="Enter your Password" required>
                </label>

                <label>
                    <span>Username</span>
                    <input type="text" name="username" placeholder="Enter your Username" required>
                </label>

                <label>
                    <span>Password</span>
                    <input type="password" name="password" placeholder="Enter your Password" required>
                </label>


                <div class="button-wrap">
                    <button type="submit" onclick="solve()">
                        Submit
                    </button>
                </div>
            </form>
        </section>
```

## CSS Animation

```css
.login {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 25rem;
    width: 20rem;
    border: 2px solid white;
    border-radius: 5px;
    background-color: white;
    gap: 1rem;
    margin: auto;
}

form {
    display: flex;
    flex-direction: column;
    gap: 1rem;
}

form label {
    position: relative;
    display: flex;
    align-items: center;

}

form input {
    color: black;
    background: none;
    padding: 0.625rem;
    border: 2px solid black;
    border-radius: 5px;
}

form span {
    position: absolute;
    top: 0;
    left: 0;
    translate: 0.624rem 0.625rem;
    color: black;
    background-color: white;
    padding-inline: 0.25rem;
    border: 2px solid transparent;
    border-radius: 2.5px;
    transition: translate 250ms, background-color 250ms, border-color 250ms;
}

form label:focus-within span,
form:not(:has(:placeholder-shown)) label span {
    translate: 0.625rem -.7rem;
    border-color: black;
}

form ::placeholder {
    color: transparent;
}

button {
    text-decoration: none;
    background-color: seagreen;
    color: white;
    border: none;
    border-radius: 2.5px;
    width: 5rem;
    height: 2rem;
}

button:hover {
    cursor: pointer;
}

button:focus {
    box-shadow: inset 0 0 10px rgb(0, 61, 0);
}
```



# Integration

## Post route

```js
app.post('/gegevens-form/:stakeholder_type', function (request, response) {
})
```

## Get route

```js
app.get('/gegevens-form/:stakeholder_type', function (request, response) {
    var stakeholderType = request.params.stakeholder_type 
    response.render('gegevens-form', {
        stakeholder: stakeholdersData.data,
        company: companiesData.data,
    })
})
```

# Testing 

## CSS animation

https://github.com/smolgeorgie/CrossmarX-pleasurableUI/assets/144005439/5328ff1f-e922-4e65-b8dc-74a28431ca4e

https://github.com/smolgeorgie/CrossmarX-pleasurableUI/assets/144005439/46bfd4f2-ac7b-4434-a6f2-0bf7743322b4

## Lighthouse

The score of 95, generally considered excellent, indicates the website is very fast and provides a smooth user experience. The note about estimated values suggests the tool analyzes various factors and provides an overall performance rating, but real-world performance may differ slightly.

![Uploading lighthouse mobile.png…]()

<img width="663" alt="desktop lighthouse" src="https://github.com/smolgeorgie/CrossmarX-pleasurableUI/assets/144005439/7e958525-7058-4900-90c3-7dfb3692c370">





