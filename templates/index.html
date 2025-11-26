from flask import Flask, render_template, request, jsonify, send_file
import os
import pandas as pd
from formatting_tool.format import process_formatting
from transformation_tool.tool import ExcelTransformationTool

app = Flask(__name__)

UPLOAD_FOLDER = 'uploads'
OUTPUT_FOLDER = 'outputs'

os.makedirs(UPLOAD_FOLDER, exist_ok=True)
os.makedirs(OUTPUT_FOLDER, exist_ok=True)

# Initialize transformation tool
transformer = ExcelTransformationTool()

@app.route('/')
def home():
    return render_template('index.html')

@app.route('/upload', methods=['POST'])
def upload_file():
    file = request.files['file']
    if file:
        filepath = os.path.join(UPLOAD_FOLDER, file.filename)
        file.save(filepath)
        return jsonify({'status': 'success', 'filename': file.filename})
    return jsonify({'status': 'fail', 'message': 'No file uploaded'})

@app.route('/format', methods=['POST'])
def format_file():
    data = request.json
    filename = data.get('filename')
    if not filename:
        return jsonify({'status': 'fail', 'message': 'No filename provided'})

    input_path = os.path.join(UPLOAD_FOLDER, filename)
    output_path = os.path.join(OUTPUT_FOLDER, 'formatted_output.xlsx')

    try:
        process_formatting(input_path, output_path)
        return jsonify({'status': 'success'})
    except Exception as e:
        return jsonify({'status': 'error', 'message': str(e)})

@app.route('/transform', methods=['POST'])
def transform_file():
    data = request.json
    filename = data.get('filename')
    if not filename:
        return jsonify({'status': 'fail', 'message': 'No filename provided'})

    input_path = os.path.join(UPLOAD_FOLDER, filename)
    output_path = os.path.join(OUTPUT_FOLDER, 'transformed_output.xlsx')
    report_path = os.path.join(OUTPUT_FOLDER, 'mapping_report.xlsx')

    try:
        result_df, mapping_report = transformer.process_excel_file(input_path)
        transformer.save_results(result_df, mapping_report, output_path, report_path)
        return jsonify({'status': 'success'})
    except Exception as e:
        return jsonify({'status': 'error', 'message': str(e)})

@app.route('/preview/<tool>')
def preview(tool):
    if tool == 'format':
        path = os.path.join(OUTPUT_FOLDER, 'formatted_output.xlsx')
    elif tool == 'transform':
        path = os.path.join(OUTPUT_FOLDER, 'transformed_output.xlsx')
    else:
        return "Invalid tool", 400

    if not os.path.exists(path):
        return f"{tool.capitalize()} file not found", 404

    try:
        df = pd.read_excel(path)
        html_table = df.head(50).to_html(index=False, classes='excel-table')
        return render_template('preview.html', table=html_table, tool=tool)
    except Exception as e:
        return f"Error reading file: {e}", 500

@app.route('/download/<tool>')
def download(tool):
    if tool == 'format':
        path = os.path.join(OUTPUT_FOLDER, 'formatted_output.xlsx')
    elif tool == 'transform':
        path = os.path.join(OUTPUT_FOLDER, 'transformed_output.xlsx')
    else:
        return "Invalid tool", 400
    return send_file(path, as_attachment=True)

if __name__ == '__main__':
    app.run(debug=True)