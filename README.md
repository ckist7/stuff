import requests
       from bs4 import BeautifulSoup
       import pronouncing
       import random
       import os
       import xml.etree.ElementTree as ET
     
       WEBHOOK = "https://discord.com/api/webhooks/1481300360705609970/nAVFEWBo4VGDCnlDnVa0UfYRzSyMiN5-EmcA88CXNdZ396nN9OGArYquhNXJXdcWQ2KO"
     
      BBC_URL = "https://www.bbc.com"
    
      def get_headlines():
          r = requests.get(BBC_URL)
          soup = BeautifulSoup(r.text, "html.parser")
    
          headlines = []
          for h in soup.select("h2"):
              text = h.get_text(strip=True)
              if text and len(text.split()) > 2:
                  headlines.append(text)
    
          return headlines
  
    
      def syllables(word):
          phones = pronouncing.phones_for_word(word.lower())
          if phones:
              return pronouncing.syllable_count(phones[0])
          return 1
    
    
      def words_from_headlines(headlines):
          words = []
          for title in headlines:
              for word in title.split():
                  word = "".join(c for c in word if c.isalpha())
                  if word:
                      words.append(word.lower())
          return words
    
    
      def build_line(words, target):
          line = []
          count = 0
    
          random.shuffle(words)
    
          for word in words:
              s = syllables(word)
    
              if count + s <= target:
                  line.append(word)
                  count += s
    
              if count == target:
                  break
    
          return " ".join(line)
    
    
      def generate_haiku(words):
          line1 = build_line(words, 5)
          line2 = build_line(words, 7)
          line3 = build_line(words, 5)
    
          return f"{line1}\n{line2}\n{line3}"
    
    
      def post_to_discord(text):
          data = {"content": f"📰 BBC Haiku:\n\n{text}"}
          requests.post(WEBHOOK, json=data)

 
      def main():
          headlines = get_headlines()
          words = words_from_headlines(headlines)
    
          haiku = generate_haiku(words)
    
          print("\nGenerated Haiku:\n")
          print(haiku)
    
          post_to_discord(haiku)
    
    
    if __name__ == "__main__":
          main()
