# oddball-code-challenge-repo-1755198748316

```markdown
# Coding Challenge

## Problem Description
You are tasked with building a simple form management system for a fictional government website. This system will allow users to create, validate, and submit forms dynamically. The forms should follow a schema-based structure, allowing for easy updates and modifications. Your goal is to implement the front-end using React and the back-end using Ruby on Rails.

## Requirements
1. **Front-End:**
   - Create reusable React components for form fields (text input, radio buttons, checkboxes, dropdowns).
   - Implement a dynamic form builder that takes a JSON schema as input and generates the corresponding form fields.
   - Add client-side validation to ensure all fields meet the specified requirements (e.g., required fields, valid email format).
   - Ensure the UI is accessible and compliant with WCAG and Section 508 standards.

2. **Back-End:**
   - Create a Ruby on Rails API that supports the following endpoints:
     - `POST /api/forms` - to submit form data.
     - `GET /api/forms` - to retrieve existing forms.
   - Implement data validation on the server side to ensure that the submitted forms are in the correct format.
   - Store form submissions in a database (SQLite for simplicity).
   - Follow RESTful conventions and ensure your API is secure.

3. **Testing:**
   - Write unit tests for both the front-end and back-end components.
   - Use a testing framework appropriate for your chosen technologies (e.g., Jest for React, RSpec for Rails).

## Technical Specifications
- **Front-End:** React, JavaScript (ES6+), CSS (you can use any styling method you prefer, such as CSS modules or styled-components).
- **Back-End:** Ruby on Rails (version 6 or above), SQLite database.
- **Version Control:** Use Git for version control, and create a GitHub repository for your project.
- **Deployment:** You can use any cloud platform (e.g., Heroku, AWS) to deploy your application.

## Evaluation Criteria
- **Functionality:** Does the application meet all specified requirements?
- **Code Quality:** Is the code well-structured, readable, and maintainable? Are best practices followed?
- **Testing:** Are there adequate tests in place for both front-end and back-end?
- **Accessibility:** Is the application compliant with accessibility standards?
- **User Experience:** Is the UI intuitive and user-friendly?

## Submission Instructions
1. Fork the provided repository or create a new one on GitHub.
2. Implement the required functionality according to the specifications.
3. Write tests for your application and ensure they pass.
4. Deploy your application to a cloud platform and provide the live URL in your submission.
5. Submit your GitHub repository link along with the live URL of your application to the hiring manager.

## Starter Code
Below are starter code files with some intentional bugs to fix as part of the challenge.

### Frontend Starter Code (React)
**`FormBuilder.js`**
```javascript
import React, { useState } from 'react';

const FormBuilder = ({ schema }) => {
  const [formData, setFormData] = useState({});

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData({
      ...formData,
      [name]: value,
    });
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    // Submit form data
    fetch('/api/forms', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(formData),
    })
    .then(response => response.json())
    .then(data => console.log(data));
  };

  return (
    <form onSubmit={handleSubmit}>
      {schema.fields.map((field, index) => (
        <div key={index}>
          <label>{field.label}</label>
          <input
            type={field.type}
            name={field.name}
            onChange={handleChange}
            required={field.required}
          />
        </div>
      ))}
      <button type="submit">Submit</button>
    </form>
  );
};

export default FormBuilder;
```

### Backend Starter Code (Ruby on Rails)
**`forms_controller.rb`**
```ruby
class FormsController < ApplicationController
  def create
    form = Form.new(form_params)
    if form.save
      render json: { message: 'Form submitted successfully!' }, status: :created
    else
      render json: { errors: form.errors.full_messages }, status: :unprocessable_entity
    end
  end

  def index
    forms = Form.all
    render json: forms
  end

  private

  def form_params
    params.require(:form).permit(:name, :email, :message) # Adjust according to your form fields
  end
end
```

**Note:** The starter code contains bugs. You will need to identify and fix them as part of your challenge. Good luck!
```