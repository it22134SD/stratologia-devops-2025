from flask import Flask, request, jsonify, render_template

#from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route('/')
def home():
    return render_template('form.html')
    #return 'Welcome to the Military Application!'
    

@app.route('/register', methods=['POST'])
def register():
    data = request.get_json()

    print("New Registration:", flush=True)
    print("Full name:", data.get("full_name"), flush=True)
    print("Email:", data.get("email"), flush=True)
    print("Option:", data.get("option"), flush=True)
    print("Branch:", data.get("branch"), flush=True)

    return jsonify({"message": "Registration successful!"}), 200

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0')
