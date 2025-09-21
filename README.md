from flask import Flask, request, redirect, render_template_string

app = Flask(__name__)

tasks = []

HTML_TEMPLATE = """
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>To-Do List</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        body { background: #f8f9fa; padding: 30px; }
        .card { max-width: 600px; margin: auto; }
    </style>
</head>
<body>
    <div class="card shadow">
        <div class="card-body">
            <h2 class="card-title text-center">📝 To-Do List</h2>
            <form method="post" class="d-flex mb-3">
                <input type="text" name="task" class="form-control" placeholder="Enter new task" required>
                <button type="submit" class="btn btn-primary ms-2">Add</button>
            </form>
            <ul class="list-group">
                {% for i, task in enumerate(tasks) %}
                    <li class="list-group-item d-flex justify-content-between align-items-center">
                        {{ task }}
                        <a href="/delete/{{ i }}" class="btn btn-sm btn-danger">Delete</a>
                    </li>
                {% endfor %}
                {% if not tasks %}
                    <li class="list-group-item text-center text-muted">No tasks yet</li>
                {% endif %}
            </ul>
        </div>
    </div>
</body>
</html>
"""

@app.route("/", methods=["GET", "POST"])
def home():
    if request.method == "POST":
        task = request.form.get("task")
        if task:
            tasks.append(task)
        return redirect("/")
    return render_template_string(HTML_TEMPLATE, tasks=tasks)

@app.route("/delete/<int:task_id>")
def delete(task_id):
    if 0 <= task_id < len(tasks):
        tasks.pop(task_id)
    return redirect("/")

if __name__ == "__main__":
    app.run(debug=True)
