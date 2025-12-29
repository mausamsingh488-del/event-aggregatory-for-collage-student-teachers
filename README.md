  
# event_aggregator_college.py
# A simple event aggregator web app for college students using Flask.
# Run this script in VS Code with Python installed. Install dependencies: pip install flask
# Access at http://127.0.0.1:5000/

from flask import Flask, request, render_template_string, jsonify
from datetime import datetime
import json

app = Flask(__name__)

# In-memory storage for events (use a database for production)
events = []

@app.route('/')
def home():
    # Sort events by date
    sorted_events = sorted(events, key=lambda x: x['date'])
    return render_template_string('''
    <!DOCTYPE html>
    <html>
    <head>
        <title>College Event Aggregator</title>
        <style>
            body { font-family: Arial, sans-serif; margin: 20px; }
            .container { max-width: 800px; margin: auto; }
            .event { border: 1px solid #ccc; padding: 10px; margin-bottom: 10px; border-radius: 5px; }
            .event h3 { margin-top: 0; }
            form { margin-bottom: 20px; }
            select, input, textarea { width: 100%; margin-bottom: 10px; }
        </style>
    </head>
    <body>
        <div class="container">
            <h1>College Event Aggregator</h1>
            <p>Discover and share events on campus! Add your own or browse what's happening.</p>
            
            <h2>Add an Event</h2>
            <form action="/add_event" method="post">
                <label>Title: <input type="text" name="title" required></label>
                <label>Date: <input type="datetime-local" name="date" required></label>
                <label>Location: <input type="text" name="location" required></label>
                <label>Category: 
                    <select name="category">
                        <option value="academic">Academic</option>
                        <option value="social">Social</option>
                        <option value="sports">Sports</option>
                        <option value="club">Club</option>
                        <option value="other">Other</option>
                    </select>
                </label>
                <label>Description: <textarea name="description" rows="3" required></textarea></label>
                <button type="submit">Add Event</button>
            </form>
            
            <h2>Upcoming Events</h2>
            <div id="events">
                {% for event in events %}
                <div class="event">
                    <h3>{{ event['title'] }}</h3>
                    <p><strong>Date:</strong> {{ event['date'] }}</p>
                    <p><strong>Location:</strong> {{ event['location'] }}</p>
                    <p><strong>Category:</strong> {{ event['category'] }}</p>
                    <p>{{ event['description'] }}</p>
                </div>
                {% endfor %}
            </div>
        </div>
    </body>
    </html>
    ''', events=sorted_events)

@app.route('/add_event', methods=['POST'])
def add_event():
    title = request.form['title']
    date_str = request.form['date']
    location = request.form['location']
    category = request.form['category']
    description = request.form['description']
    
    # Parse date
    try:
        date_obj = datetime.fromisoformat(date_str)
        formatted_date = date_obj.strftime('%Y-%m-%d %H:%M')
    except ValueError:
        formatted_date = date_str  # Fallback
    
    events.append({
        'title': title,
        'date': formatted_date,
        'location': location,
        'category': category,
        'description': description
    })
    
    return home()

if __name__ == '__main__':
    app.run(debug=True)


# event-aggregatory-for-collage-student-teachers
“A web-based Event Aggregator application that allows colleges to organize and display academic and extracurricular events for students and teachers. Built using HTML, CSS, JavaScript.”
