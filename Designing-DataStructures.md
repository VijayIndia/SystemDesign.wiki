Topics :<br><br> 
[1)Inverted Index](https://github.com/VijayIndia/SystemDesign/wiki/Designing-DataStructures#inverted-index)<br>
[2)Consistent Hashing](https://github.com/VijayIndia/SystemDesign/wiki/Designing-DataStructures#consistent-hashing-)<br>

# 1)Inverted Index:

## Building Index: 

Original: "The Quick Brown Fox jumps over the lazy dog!"

1. Tokenize: ["The", "Quick", "Brown", "Fox", "jumps", "over", "the", "lazy", "dog"]<br>
2. Lowercase: ["the", "quick", "brown", "fox", "jumps", "over", "the", "lazy", "dog"]<br>
3. Remove stop words: ["quick", "brown", "fox", "jumps", "lazy", "dog"]//(Common words like "the", "over" don't help distinguish documents<br>
4. Stem: ["quick", "brown", "fox", "jump", "lazi", "dog"]//("jumps" → "jump", "lazy" → "lazi" so "jumping" matches "jumps")<br>
5. Add to posting lists with position:<br>
   "quick" → Doc1:pos1<br>
   "brown" → Doc1:pos2<br>
   "fox"   → Doc1:pos3<br>
   "jump"  → Doc1:pos4<br>
   ...<br>

## Data Storage in Index:
i)Store text in document as key and Doc Name as Value ,<br>
      &nbsp;&nbsp;&nbsp;text is key and List<Doc> as Value<br>

&nbsp;&nbsp;&nbsp;Ex: Python - Doc1,Doc2,Doc3<br>
&nbsp;&nbsp;&nbsp;    java  - Doc1,Doc4,Doc5<br>
 
ii)We also add the Frequency of that word in doc and position of that word in doc and Word length<br>

Ex:<br> Python - Doc1 - TF : 3 time, pos:[3,100,200], doc length=1000,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Doc2 - TF : 2 time, pos:[3,80], doc length=700 ,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Doc3 - TF : 1 time, pos:[2,80], doc length=300<br>
&nbsp;&nbsp;&nbsp;    java  - Doc1 - TF : 3 time, pos:[3,100,200], doc length=1000,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Doc2 - TF : 2 time, pos:[3,80], doc length=700,<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Doc3 - TF : 1 time, pos:[2,80], doc length=300<br>

## Query Execution:

This step only finds the documents associated with that keyword <br>

1. Fetch posting list for "python": [Doc42, Doc187, Doc2041]
2. Fetch posting list for "tutorial": [Doc42, Doc88, Doc2041]
Query: "python AND tutorial" //Intersect: [Doc42, Doc2041]
Query: "python OR java"  //Union: merge and deduplicate
Query: "python NOT beginner" // Remove intersection from first list

## Relevance Ranking:

This step scores the documents based on 

Inverse Document Frequency(IDF) - How rare is this term across all documents ?<br>
Score = TF × IDF<br>

**Example:**<br>
  &nbsp;&nbsp;&nbsp;Doc A: mentions "python" 10 times, 1000 words total<br>
  &nbsp;&nbsp;&nbsp;Doc B: mentions "python" 5 times, 100 words total<br>
  &nbsp;&nbsp;&nbsp;Doc B is probably more focused on Python despite fewer mentions.<br>


# 2)Consistent Hashing : 

Problem with Hashing is only when add/remove a server we needed to rehash it , which is called as Consistent Hashing<br>

i)<br>
ii)Virtual Nodes<br>

