# Short Response Questions

Answer the following questions in your own words. Each response should be 2-4 sentences.

## Question 1: Accessibility

What is accessibility and why does it matter? Name at least two ways that labels make our form inputs more accessible?

**Your Answer:**
- **Accessibility** is basically the practice of ensuring digital content is easy to use by every individual. **Accessibility matters because it makes forms easier to fill out.
- Two  labels that make our form inputs more accessible are:
    - The **<label>** element, this is the main way to connect text with an input. We use the **for** attribute to match the input's id. 
    - Example: 
    <label for="number-of-tickets">Number of Tickets</label>
    <input type="number" id="number-of-tickets"

## Question 2: The `name` vs `id` Attribute

`for`, `name` and `id` are attributes we put on form labels and inputs, but they serve different purposes. Explain what each attribute is used for.

**Your Answer:**
- The `for` attribute is used for identifying a specific element on a page. It's purpose is to target specific elements for styling and connect internal page links.
- The `name` attribute is used for the `<label>` elements and linking them to an input. It improves accessibility and usability.
-  The `id` attribute is used for identifying the data when it is sent to servers. It's purpose is for packing data into key value pairs, the `name` becomes the key. 

## Question 3: Input Types

Why do we use specific input types like `type="email"` or `type="number"` instead of just using `type="text"` for everything? What advantages do they provide?

**Your Answer:**
- We use specific input types like `type="email"`, `type="number"`, `type="text"` to determine what type of data will be accepted in the input.
- Using different input types allows the browser to easily detect if the value entered in an **email** or **url** matches the input type. Input types like **number** or **range** allow us to set a minimum and maximum attribute that the browser will enforce.

## Question 4: Form Submission

Form data is typically sent to a server (a computer that receives the data and does something with it). Provide an example of a real web application that uses a form and, to the best of your ability, explain what the application does with that form data.

**Your Answer:**
- 