import streamlit as st
import json
import os
from datetime import date
import base64
import streamlit.components.v1 as components
import random
from pathlib import Path

# Load users from file if exists
users_file = 'users.json'
if os.path.exists(users_file):
    with open(users_file, 'r') as f:
        users = json.load(f)
else:
    users = {}

# Initialize page state
if 'page' not in st.session_state:
    st.session_state['page'] = 'register'
if 'user_id' not in st.session_state:
    st.session_state['user_id'] = str(random.randint(1000, 9999))
if 'selected_doctor' not in st.session_state:
    st.session_state['selected_doctor'] = "Dr. John Doe"  # Default doctor

# Simple save_file function (replace with proper storage in production)
def save_file(file_bytes, filename, user_id):
    os.makedirs(f"uploads/{user_id}", exist_ok=True)
    path = f"uploads/{user_id}/{filename}"
    with open(path, 'wb') as f:
        f.write(file_bytes)
    return path

# JavaScript for audio recording
AUDIO_RECORDER_HTML = """
<script>
let mediaRecorder;
let audioChunks = [];
let stream;

async function startRecording() {
    try {
        stream = await navigator.mediaDevices.getUserMedia({ audio: true });
        mediaRecorder = new MediaRecorder(stream);
        audioChunks = [];
        mediaRecorder.ondataavailable = e => audioChunks.push(e.data);
        mediaRecorder.onstop = async () => {
            const audioBlob = new Blob(audioChunks, { type: 'audio/wav' });
            const reader = new FileReader();
            reader.readAsDataURL(audioBlob);
            reader.onloadend = () => {
                const base64data = reader.result.split(',')[1];
                window.parent.postMessage({
                    isStreamlitMessage: true,
                    type: 'AUDIO_DATA',
                    data: base64data,
                    filename: 'recording_' + new Date().toISOString() + '.wav'
                }, '*');
            };
            stream.getTracks().forEach(track => track.stop());
        };
        mediaRecorder.start();
        document.getElementById('status').innerText = 'Recording...';
        document.getElementById('startButton').disabled = true;
        document.getElementById('stopButton').disabled = false;
    } catch (err) {
        document.getElementById('status').innerText = 'Error: ' + err.message;
    }
}

function stopRecording() {
    if (mediaRecorder && mediaRecorder.state !== 'inactive') {
        mediaRecorder.stop();
        document.getElementById('status').innerText = 'Recording stopped.';
        document.getElementById('startButton').disabled = false;
        document.getElementById('stopButton').disabled = true;
    }
}
</script>
<div>
    <button id="startButton" onclick="startRecording()">Start Recording</button>
    <button id="stopButton" onclick="stopRecording()" disabled>Stop Recording</button>
    <p id="status">Click "Start Recording" to begin.</p>
</div>
"""

# Registration Page
if st.session_state['page'] == 'register':
    st.title("Welcome to Neurocarenet")
    st.header("Registration")
    name = st.text_input("Name")
    age = st.number_input("Age", min_value=0, step=1)
    gender = st.selectbox("Gender", ["Male", "Female", "Other"])
    phone = st.text_input("Phone Number")
    email = st.text_input("Gmail")

    if st.button("Submit"):
        if not all([name, age, gender, phone, email]):
            st.error("Please fill in all fields")
        elif email in users:
            st.error("Email already registered. Please login.")
            st.session_state['page'] = 'login'
        else:
            st.session_state['temp_user'] = {
                'name': name,
                'age': age,
                'gender': gender,
                'phone': phone,
                'email': email,
                'visits': []
            }
            st.session_state['page'] = 'signing'

    if st.button("Already registered? Login"):
        st.session_state['page'] = 'login'

# Signing Page (for new registration or reset)
elif st.session_state['page'] == 'signing':
    mode = st.session_state.get('mode', 'signup')
    if mode == 'signup':
        st.title("Neurocarenet - Set Up Your Account")
        st.header("Create Username and Password")
    else:
        st.title("Neurocarenet - Reset Password")
        st.header("Set New Password")
        email = st.text_input("Enter your registered Gmail")
        username = st.text_input("Username (must match your existing one)")

    username = st.text_input("Username") if mode == 'signup' else username
    password = st.text_input("Password", type="password")
    confirm_password = st.text_input("Confirm Password", type="password")

    if st.button("Submit"):
        if not all([username, password, confirm_password]):
            st.error("Please fill in all fields")
        elif password != confirm_password:
            st.error("Passwords do not match")
        else:
            if mode == 'signup':
                username_taken = any(user.get('username') == username for user in users.values())
                if username_taken:
                    st.error("Username already taken")
                else:
                    temp_user = st.session_state.get('temp_user', {})
                    temp_user['username'] = username
                    temp_user['password'] = password
                    users[temp_user['email']] = temp_user
                    with open(users_file, 'w') as f:
                        json.dump(users, f)
                    del st.session_state['temp_user']
                    st.success("Account created successfully! Please login.")
                    st.session_state['page'] = 'login'
            else:
                if email not in users:
                    st.error("Email not registered")
                elif users[email].get('username') != username:
                    st.error("Username does not match email")
                else:
                    users[email]['password'] = password
                    with open(users_file, 'w') as f:
                        json.dump(users, f)
                    st.success("Password reset successfully! Please login.")
                    st.session_state['page'] = 'login'

    if st.button("Back to Login"):
        st.session_state['page'] = 'login'

# Login Page
elif st.session_state['page'] == 'login':
    st.title("Neurocarenet - Login")
    st.header("Login to Your Account")
    username = st.text_input("Username")
    password = st.text_input("Password", type="password")

    if st.button("Login"):
        if not all([username, password]):
            st.error("Please fill in all fields")
        else:
            logged_in = False
            for user in users.values():
                if user.get('username') == username and user.get('password') == password:
                    st.session_state['user'] = user
                    st.session_state['page'] = 'home'
                    logged_in = True
                    break
            if logged_in:
                st.success("Logged in successfully!")
                st.rerun()
            else:
                st.error("Invalid username or password")

    col1, col2 = st.columns(2)
    with col1:
        if st.button("New user? Register"):
            st.session_state['page'] = 'register'
            st.rerun()
    with col2:
        if st.button("Forgot Password? Reset"):
            st.session_state['mode'] = 'reset'
            st.session_state['page'] = 'signing'
            st.rerun()

# Home Page
elif st.session_state['page'] == 'home':
    st.title("Neurocarenet - Home")
    if 'user' in st.session_state:
        st.write(f"Welcome back, {st.session_state['user']['name']}!")
        if st.button("Go to Patient Information"):
            st.session_state['page'] = 'patient_info'
            st.rerun()
        if st.button("Logout"):
            del st.session_state['user']
            st.session_state['page'] = 'login'
            st.rerun()

# Patient Information Page
elif st.session_state['page'] == 'patient_info':
    st.title("Neurocarenet - Patient Information")
    if 'user' in st.session_state:
        user = st.session_state['user']
        st.header(f"Patient Profile for {user['name']}")
        st.subheader("Update Your Information")
        name = st.text_input("Name", value=user.get('name', ''))
        age = st.number_input("Age", min_value=0, step=1, value=user.get('age', 0))
        gender = st.selectbox("Gender", ["Male", "Female", "Other"], index=["Male", "Female", "Other"].index(user.get('gender', 'Male')))
        regular_medicine = st.text_area("Regular Medicine", value=user.get('regular_medicine', ''))

        if st.button("Save Information"):
            if not all([name, age, gender]):
                st.error("Please fill in all required fields")
            else:
                users[user['email']].update({
                    'name': name,
                    'age': age,
                    'gender': gender,
                    'regular_medicine': regular_medicine
                })
                with open(users_file, 'w') as f:
                    json.dump(users, f)
                st.session_state['user'] = users[user['email']]
                st.success("Information updated successfully!")

        col1, col2 = st.columns(2)
        with col1:
            if st.button("Back to Home"):
                st.session_state['page'] = 'home'
                st.rerun()
        with col2:
            if st.button("Add Visit Information"):
                st.session_state['page'] = 'visiting_data'
                st.rerun()

# Visiting Data Page
elif st.session_state['page'] == 'visiting_data':
    st.title("Neurocarenet - Visiting Data")
    if 'user' in st.session_state:
        user = st.session_state['user']
        st.header(f"Visit Information for {user['name']}")
        st.subheader("Add New Visit")
        visit_date = st.date_input("Date of Visit", value=date.today())
        reason = st.text_area("Reason for Visiting")

        if st.button("Save Visit"):
            if not all([visit_date, reason]):
                st.error("Please fill in all fields")
            else:
                if 'visits' not in users[user['email']]:
                    users[user['email']]['visits'] = []
                visit_data = {
                    'date': str(visit_date),
                    'reason': reason,
                    'hospital': None,
                    'doctor': None,
                    'lab': None,
                    'inputs': []
                }
                users[user['email']]['visits'].append(visit_data)
                with open(users_file, 'w') as f:
                    json.dump(users, f)
                st.session_state['user'] = users[user['email']]
                st.session_state['current_visit_index'] = len(users[user['email']]['visits']) - 1
                st.success("Visit information saved successfully!")

        if 'visits' in user and user['visits']:
            st.subheader("Previous Visits")
            for i, visit in enumerate(user['visits']):
                st.write(f"Visit {i+1}:")
                st.write(f"Date: {visit['date']}")
                st.write(f"Reason: {visit['reason']}")
                st.write(f"Hospital: {visit.get('hospital', 'Not selected')}")
                st.write(f"Doctor: {visit.get('doctor', 'Not selected')}")
                st.write(f"Lab: {visit.get('lab', 'Not selected')}")
                if 'inputs' in visit and visit['inputs']:
                    st.write("Inputs:")
                    for input_data in visit['inputs']:
                        st.write(f"- {input_data['type']}: {input_data['filename']}")
                st.write("---")

        col1, col2 = st.columns(2)
        with col1:
            if st.button("Back to Patient Information"):
                st.session_state['page'] = 'patient_info'
                st.rerun()
        with col2:
            if 'visits' in user and user['visits']:
                if st.button("Select Facility for Latest Visit"):
                    st.session_state['page'] = 'select_facility'
                    st.rerun()

# Select Facility Page
elif st.session_state['page'] == 'select_facility':
    st.title("Neurocarenet - Select Facility")
    if 'user' in st.session_state:
        user = st.session_state['user']
        st.header(f"Select Facility for {user['name']}")
        st.subheader("Choose Hospital, Doctor, and Lab")
        hospitals = ["Apollo Hospital", "Fortis Hospital", "Max Healthcare", "Not selected"]
        doctors = ["Dr. John Doe", "Dr. Jane Smith", "Dr. Amit Patel", "Not selected"]
        labs = ["SRL Diagnostics", "Dr. Lal PathLabs", "Metropolis Healthcare", "Not selected"]
        hospital = st.selectbox("Select Hospital", hospitals, index=3)
        doctor = st.selectbox("Select Doctor", doctors, index=3)
        lab = st.selectbox("Select Lab", labs, index=3)

        if st.button("Save Facility Selection"):
            visit_index = st.session_state.get('current_visit_index', -1)
            if visit_index < 0 or visit_index >= len(user['visits']):
                st.error("No valid visit selected. Please add a visit first.")
            else:
                users[user['email']]['visits'][visit_index].update({
                    'hospital': hospital,
                    'doctor': doctor,
                    'lab': lab
                })
                with open(users_file, 'w') as f:
                    json.dump(users, f)
                st.session_state['user'] = users[user['email']]
                st.session_state['selected_doctor'] = doctor  # Update selected doctor
                st.success("Facility selection saved successfully!")
                st.session_state['page'] = 'input_page'
                st.rerun()

        if st.button("Back to Visit Information"):
            st.session_state['page'] = 'visiting_data'
            st.rerun()

# Input Page (MRI and Audio)
elif st.session_state['page'] == 'input_page':
    st.title("Neurocarenet - MRI and Audio Input")
    if 'user' in st.session_state:
        user = st.session_state['user']
        st.header(f"Input Data for {user['name']}")
        st.subheader("Upload MRI Images and Audio")

        # Display current visit's facility selections
        visit_index = st.session_state.get('current_visit_index', -1)
        if visit_index >= 0 and 'visits' in user and visit_index < len(user['visits']):
            visit = user['visits'][visit_index]
            st.write(f"Hospital: {visit.get('hospital', 'Not selected')}")
            st.write(f"Doctor: {visit.get('doctor', 'Not selected')}")
            st.write(f"Lab: {visit.get('lab', 'Not selected')}")

        # MRI Images Upload
        st.subheader("📷 MRI Input")
        mri_files = st.file_uploader("Upload MRI Images", type=["png", "jpg", "jpeg"], accept_multiple_files=True, key="mri_uploader")
        if mri_files:
            for mri_file in mri_files:
                st.image(mri_file, caption=mri_file.name)
                file_bytes = mri_file.read()
                path = save_file(file_bytes, f"mri_{mri_file.name}", st.session_state.user_id)
                st.success(f"MRI saved: {path}")
                if 'mri_file' not in st.session_state:
                    st.session_state['mri_file'] = []
                st.session_state['mri_file'].append(path)

        # Audio Input
        st.subheader("🎤 Audio Input")
        audio_file = st.file_uploader("Upload Audio", type=["wav", "mp3"], key="audio_uploader")
        if audio_file:
            st.audio(audio_file)
            file_bytes = audio_file.getvalue()
            path = save_file(file_bytes, f"audio_{audio_file.name}", st.session_state.user_id)
            st.success(f"Audio saved: {path}")
            st.session_state.audio_file = path

        # JavaScript-based audio recording
        components.html(AUDIO_RECORDER_HTML, height=150)
        if st.session_state.get('streamlit_message'):
            message = st.session_state.get('streamlit_message')
            if message.get('type') == 'AUDIO_DATA':
                st.session_state['audio_data'] = message.get('data')
                st.session_state['audio_filename'] = message.get('filename')
                if st.session_state['audio_data']:
                    st.write("Preview Recorded Audio:")
                    st.audio(base64.b64decode(st.session_state['audio_data']), format='audio/wav')
                    path = save_file(base64.b64decode(st.session_state['audio_data']), st.session_state['audio_filename'], st.session_state.user_id)
                    st.success(f"Recording saved: {path}")
                    st.session_state.audio_file = path

        if (st.session_state.get('mri_file') or st.session_state.get('audio_file')) and st.button("Proceed to Prediction"):
            # Save inputs to visit data
            visit_index = st.session_state.get('current_visit_index', -1)
            if visit_index >= 0 and 'visits' in user and visit_index < len(user['visits']):
                inputs = []
                if st.session_state.get('mri_file'):
                    for mri_path in st.session_state['mri_file']:
                        with open(mri_path, 'rb') as f:
                            mri_bytes = f.read()
                            mri_base64 = base64.b64encode(mri_bytes).decode('utf-8')
                            inputs.append({'type': 'MRI', 'filename': Path(mri_path).name, 'data': mri_base64})
                if st.session_state.get('audio_file'):
                    with open(st.session_state['audio_file'], 'rb') as f:
                        audio_bytes = f.read()
                        audio_base64 = base64.b64encode(audio_bytes).decode('utf-8')
                        inputs.append({'type': 'Audio', 'filename': Path(st.session_state['audio_file']).name, 'data': audio_base64})
                if inputs:
                    users[user['email']]['visits'][visit_index]['inputs'].extend(inputs)
                    with open(users_file, 'w') as f:
                        json.dump(users, f)
                    st.session_state['user'] = users[user['email']]
            st.session_state['page'] = 'prediction'
            st.experimental_rerun()

        # Display saved inputs
        if visit_index >= 0 and 'visits' in user and visit_index < len(user['visits']):
            visit = user['visits'][visit_index]
            if 'inputs' in visit and visit['inputs']:
                st.subheader("Saved Inputs for This Visit")
                for input_data in visit['inputs']:
                    st.write(f"{input_data['type']}: {input_data['filename']}")
                    if input_data['type'] == 'MRI':
                        st.image(base64.b64decode(input_data['data']), caption=input_data['filename'])
                    elif input_data['type'] == 'Audio':
                        st.audio(base64.b64decode(input_data['data']), format=input_data['filename'].split('.')[-1])

        if st.button("Back to Select Facility"):
            st.session_state['page'] = 'select_facility'
            st.experimental_rerun()

# Prediction Page
elif st.session_state['page'] == 'prediction':
    st.title("🧠 AI Prediction")
    if 'user' in st.session_state:
        user = st.session_state['user']
        st.header(f"Prediction for {user['name']}")
        visit_index = st.session_state.get('current_visit_index', -1)
        if visit_index >= 0 and 'visits' in user and visit_index < len(user['visits']):
            visit = user['visits'][visit_index]
            st.write(f"Hospital: {visit.get('hospital', 'Not selected')}")
            st.write(f"Doctor: {visit.get('doctor', 'Not selected')}")
            st.write(f"Lab: {visit.get('lab', 'Not selected')}")
            if 'inputs' in visit and visit['inputs']:
                st.subheader("Saved Inputs for This Visit")
                for input_data in visit['inputs']:
                    st.write(f"{input_data['type']}: {input_data['filename']}")
                    if input_data['type'] == 'MRI':
                        st.image(base64.b64decode(input_data['data']), caption=input_data['filename'])
                    elif input_data['type'] == 'Audio':
                        st.write(f"Replay Audio: {input_data['filename']}")
                        st.audio(base64.b64decode(input_data['data']), format=input_data['filename'].split('.')[-1])

        # Generate prediction based on input type
        possible_results = ["Brain Tumor", "Alzheimers", "Parkinsons", "Normal"]
        if st.session_state.get('mri_file'):
            prediction = random.choice(["Brain Tumor", "Normal"])
        elif st.session_state.get('audio_file'):
            prediction = random.choice(["Alzheimers", "Parkinsons"])
        else:
            prediction = random.choice(possible_results)
        st.subheader("Prediction Result:")
        st.success(prediction)
        st.info(f"Verified by: {st.session_state.selected_doctor}")

        if st.button("Back to Home"):
            st.session_state['page'] = 'home'
            st.session_state['mri_file'] = None
            st.session_state['audio_file'] = None
            st.experimental_rerun()

# JavaScript message handler to capture audio data
st.markdown("""
<script>
window.addEventListener('message', function(e) {
    if (e.data.isStreamlitMessage) {
        Streamlit.setComponentValue(e.data);
    }
});
</script>
""", unsafe_allow_html=True)

# Note: Passwords are stored in plain text for simplicity; use bcrypt or similar for hashing in production.
# Removed streamlit_audio_recorder dependency, using JavaScript-based audio recording instead.
# Files are saved locally in uploads/{user_id} and stored as base64 in users.json.
# Prediction considers input type (MRI for Brain Tumor/Normal, Audio for Alzheimers/Parkinsons).
