from openai import OpenAI
from dotenv import load_dotenv, find_dotenv
import os


load_dotenv(find_dotenv())

api_key = os.getenv('OPENAI_API_KEY')

client = OpenAI(api_key=api_key)

def generate_blog(paragraph_topic):
    response = client.completions.create(
        model='gpt-3.5-turbo-instruct',
        prompt=f"Write a paragraph about the following topic: {paragraph_topic}",
        max_tokens=400,
        temperature=0.3
    )
    return response.choices[0].text

keep_writing = True

while keep_writing:
    answer = input("Write a paragraph? Y for yes, anything else for no. ")
    if answer.upper() == "Y":
        paragraph_topic = input("What should this paragraph talk about? ")
        print(generate_blog(paragraph_topic))
    else:
        keep_writing = False
