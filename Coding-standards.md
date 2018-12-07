The book [Clean Code by Robert C. Martin](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882/ref=sr_1_1?ie=UTF8&qid=1544219119&sr=8-1&keywords=clean+coding) is highly recommended reading for this project. The following are some summaries of relevant standards to this project.

# Do one thing
Functions should be simple, not complex. Every function should just do the thing that its name implies. If you find that your function is doing more than one thing, or is just becoming complex or long in general, REWRITE it.

# Naming
There are right ways to name things, and wrong ways to name things. Make sure that the name for your variable or function follows these rule.
* Concise (i_am_an_example_of_a_non_concise_variable_name vs. non_concise_example)
* Descriptive (x vs. is_active) 
* Not repetitive (name_string vs. name (string is implied by the name))

# Comments
Don't write them. You're code should be self explanatory enough through the methods mentioned earlier. 