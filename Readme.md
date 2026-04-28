# Django Mini-Project
## Star Power Activate!
## CYB-2004 Spring 2026

---

To get this Django project up and running, you should do the following:

1. Create a virtual environment: "python -m venv myvenv"
2. Activate your virtual environment ".\myvenv\Scripts\activate" on Windows (script myvenv/scripts/activate on Linux/Mac)
3. Make sure Django is installed in your virtural environment "python -m pip install django"
4. Make sure Bootstrap is installed in your virtual environment "python -m pip install django-bootstrap5"
5. Make migrations "python manage.py makemigrations"
6. Apply database changes "python manage.py migrate"
5. Start the server "python manage.py runserver"

---

**Goal** To add a 5-Star (⭐⭐⭐⭐⭐) rating to each *Topic* in the Django Application.

1. You will need to add the *rating* to the **Model** in the *learning_logs* Django application (learning_logs/models.py)
    1. *Don't forget to makemigrations and migrate after making model changes*
1. When creating a Topic entry, the user should be able to choose the rating for the new Topic.
    1. *Method One - The easy way*: A drop down containing integer values 0 through 5.
    2. *Method Two - The cool way*: I wanna see some stars!
        * Here is a link to *one* solution: [Bootstrap 5-Star Rating Example](https://bootstrapexamples.com/@mason/interactive-star-rating)
        * There are many others, including pure CSS solutions, do what you feel like!
2. Anytime a *topic* is displayed, the rating should be displayed with it.
3. Commit and push all of your changes to GitHub
4. Submit the assignment on Harvey, with a screenshot of your Topic page where your star rating is shown.
