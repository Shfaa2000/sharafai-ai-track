Prompt1: I want this code in OOP:      
emp_names = ["Ahmad", "Sarah", "Omar"]
emp_types = ["FullTime", "PartTime", "FullTime"]
emp_hours = [160, 80, 150]

def calc_salaries():
    for i in range(len(emp_names)):
        if emp_types[i] == "FullTime":
            print(emp_names[i], emp_hours[i] * 25 + 500)
        else:
            print(emp_names[i], emp_hours[i] * 20)

calc_salaries()

The Reaslt of Prompt1 is:
class Employee:
    def init(self, name, emp_type, hours):
        self.name = name
        self.emp_type = emp_type
        self.hours = hours

    def calc_salary(self):
        if self.emp_type == "FullTime":
            salary = self.hours * 25 + 500
        else:
            salary = self.hours * 20
        return salary
employees = [
    Employee("Ahmad", "FullTime", 160),
    Employee("Sarah", "PartTime", 80),
    Employee("Omar", "FullTime", 150)
]
for emp in employees:
    print(emp.name, emp.calc_salary())

======================================================================================================================================
The Enhacnce Prompt of Exercise1:
calc_salaries()  بالنسبة لهذا الكود، إنه انت مهندس جودة أكواد بايثون. طبق على الدالة calc salaries باستخدام مبدأ المسؤولية الواحدة ووراثة وAbstract Class. وpolymorphism لحساب الراتب. وشرط إنه مع شرط إضافة نوع موظف جديد بدون تعديل الكود القديم. فالصيغة عطيني الكود، بعدين جدول بالنتيجة اللي عطيتني إياها بالprompt الأول، والنتيجة اللي عطيتني إياها بالprompt الثاني. يعني شو الفرق بيناتهم؟ وشو أهمية تحديد الدور إلك لحتى تعرف كيف بدك تعطيني النتيجة؟

from abc import ABC, abstractmethod
class Employee(ABC):
    def __init__(self, name, hours):
        self.name = name
        self.hours = hours

    @abstractmethod
    def calculate_salary(self):
        pass

class FullTimeEmployee(Employee):
    def calculate_salary(self):
        return self.hours * 25 + 500

class PartTimeEmployee(Employee):
    def calculate_salary(self):
        return self.hours * 20

def print_salaries(employees):
    for employee in employees:
        print(employee.name, employee.calculate_salary())

employees = [
    FullTimeEmployee("Ahmad", 160),
    PartTimeEmployee("Sarah", 80),
    FullTimeEmployee("Omar", 150),
]
print_salaries(employees)

======================================================================================================================================

Comparison of the Results from Prompt 1 and Prompt 2
Comparison point	Prompt 1 — “Convert the code to OOP”	Prompt 2 — “Review the design as a Python code quality engineer”
Program output	Ahmad = 4500, Sarah = 1600, Omar = 4250	The same names and salaries appear in the same order.
Inheritance	Both employee types get their name and hours attributes through the initializer inherited from Employee.	Both types inherit the same initializer. The Employee base class also defines an abstract method called calculate_salary().
Polymorphism	The loop calls calculate_salary() on each employee, and each type calculates the salary using its own formula.	The loop works the same way. The abstract base class also requires every concrete employee type to provide an implementation of calculate_salary().
Single Responsibility Principle	Each employee type handles its own salary calculation. A loop outside the classes prints the results.	Each employee type handles its own salary calculation, and a separate print_salaries() function displays the results.
Adding a new employee type	Add a class with a calculate_salary() method. The existing loop can process its instances without modification. If the method is missing, Python raises an error when the loop calls it.	Add a subclass of Employee, implement calculate_salary(), and include an instance in the employee list. The existing classes and print_salaries() require no changes. If the method has no implementation, Python raises an error as soon as you try to create an instance.
======================================================================================================================================

Prompt2: Make The Code More Speed.
def two_sum(nums, target):
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] + nums[j] == target:
                return [i, j]
    return None

print(two_sum([2, 7, 11, 15], 9))  # [0, 1]              

def two_sum(nums, target):
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return None
print(two_sum([2, 7, 11, 15], 9))
======================================================================================================================================

The Enhance Prompt of Exercise :
 انت كخبير جودة في بايثون وخبير في التعقيد الزمني. لازم يكون إن التعقيد الزمني O(n) وليس O(n مربع. لازم تعتمد على مرجع Dictionary HashMap. هلأ في حالات خاصة لازم إنك تاخذ بعين الاعتبار فيها مثل قائمة فارغة أو ما في حل أو حتى أرقام سالبة أو إنه تكرار نفس الرقم. كمان تاخذ بعين الاعتبار الصيغة لازم تكون كود، جدول التعقيد قبل وبعد بأول prompt وثاني prompt، زائد اختبارات assert. ف أعطيني مثل ما طلبت

 def two_sum(nums, target):
    index_by_value = {}
    result = None
    for i in range(len(nums) - 1, -1, -1):
        complement = target - nums[i]
        if complement in index_by_value:
            result = [i, index_by_value[complement]]
        index_by_value[nums[i]] = i
    return result
======================================================================================================================================

Version	Search method	Time complexity	Auxiliary space
Original code	Two nested loops check pairs of indices.	O(n²) worst case	O(1)
Prompt 1 — “Just speed up the code”	A single right-to-left pass uses a Python dictionary (dict) for lookups.	O(n) on average	O(n) worst case
Prompt 2 — Role and requirements specified	The same algorithm, with additional tests for edge cases.	O(n) on average	O(n) worst case
======================================================================================================================================

******************************From Chatgpt**************************
Prompt3: You have five files of digital proposal of digital future AI company. I need you to analyze them and give me the prompt that summarize the five files and can give the prompt to the LLM model to create a technical proposal file as them

The Resault is: The five Digital Future proposals cover three types of engagement: migration assessment, migration implementation, and disaster recovery (DR). They share a proposal structure, but the client is buying something different in each case. SINSB is buying an assessment and roadmap. Gulf Colleges and SGS are buying migration work. XSquare and KaCare need a recovery design that explains both how recovery works and what it costs to operate.    And gave me the Prompt.

******************************From Claude**************************
Prompt3: You have five files of digital proposal of digital future AI company. I need you to analyze them and give me the prompt that summarize the five files and can give the prompt to the LLM model to create a technical proposal file as them

The Result is: I read all five files (KaCare and SGS I extracted from disk). They're one family of documents, so the prompt below captures a shared template plus three variants: DR implementation (XSquare, KaCare), migration/landing zone (Gulf College, SGS), and assessment (SINSB).
Some things I noticed in the originals that the prompt deliberately avoids repeating:
XSquare says "All prices are in USD" while the commercial tables are in SAR.
KaCare's assumptions mention MySQL, but its workloads are SQL Server and Oracle.
KaCare's total is labeled "Grand Total For 3 Years" but covers one year.
Several scope sections are copy-pasted ("Out of Scope… of the Managed Services Offering").
There are typos ("Hybercare", "TCP report" instead of TCO).
Here is the prompt: but is long.
======================================================================================================================================


Prompt4: You have a file it had a million of URL links that have more iterations. Write a prompt that make the model write a program in Python language to extract the domains that is not repetition with the number of iteration for every domain that in order to from more to less in more efficient. 

The Result is: Act as a Python engineer specializing in efficient data processing. Write a Python 3 program that reads a UTF-8 text file containing about one million URLs, one per line. Output each unique domain and its occurrence count, sorted from highest to lowest count. Break ties alphabetically by domain.
Count every valid input line, including repeated URLs. Use the lowercase hostname as the domain. Ignore ports, paths, query strings, and fragments. Keep subdomains distinct: example.com and api.example.com are separate entries. Accept URLs with or without http:// or https://. Skip blank lines and malformed entries without stopping the program.
Read the file line by line, parse hostnames with urllib.parse, and use collections.Counter or a dictionary to count them in one pass. Sort only the unique domains after counting. Use only the Python standard library.
Accept input and output file paths as command-line arguments. Write the results to a CSV file with the columns domain,count. Return the complete runnable code, one example command, and a brief explanation of time and memory complexity.
======================================================================================================================================

The Enhance Prompt4: You have a file it had a million of URL links that have more iterations. Write a prompt that make the model write a program in Python language to extract the domains that is not repetition with the number of iteration for every domain that in order to from more to less in more efficient.  You are an efficient programmer that you can make code in technique فرق تصد that you can separate the code in using classes and functions that every function or class has one function that you can make it. Also I need the program or the code in less complexity. You can use O of 1 or O of n. That's the maximum. Use the reference in language to use the efficient things. And give me the evaluation of the code. Also make the iterator using map and set
The Result is: Act as a Python performance engineer. Write and evaluate a Python 3 program that reads a UTF-8 file containing about one million URLs, one per line. Produce a CSV with the header domain,count. Output each unique domain once, ordered by occurrence count from highest to lowest. Domains with the same count may appear in any order.
Domain rules:
- Count every valid line, including repeated URLs.
- Use the lowercase hostname. Ignore the port, path, query, and fragment. Keep subdomains distinct.
- Accept HTTP and HTTPS URLs and bare hostnames with optional paths. Skip blank lines and malformed entries without interrupting processing.
Design and performance:
- Apply divide-and-conquer where useful by breaking the task into parsing, counting, ordering, and writing. Give each function or class one clear responsibility.
- Stream the file line by line. Use Python’s map() as a lazy iterator to apply the parsing function. Count hostnames with a dictionary or collections.Counter.
- Use frequency buckets to avoid comparison sorting: group domains by their final count, use a set for the domains in each occupied bucket, and emit the buckets from the maximum count down to 1. Do not deduplicate input lines before counting.
- Target expected linear time with hash-based operations. Avoid sorting all URLs or all unique domains, and avoid storing the input URLs in memory. Use only the Python standard library, including urllib.parse for URL parsing.
Return:
1. Complete runnable code that accepts input and output file paths, plus one example command.
2. Assert-based tests covering repeated URLs, mixed-case hostnames, subdomains, malformed lines, empty input, and tied counts. For ties, verify the counts and descending order without assuming an alphabetical order.
3. A short evaluation of the actual code. Explain correctness, time complexity, and peak auxiliary memory. Define n as the number of input lines, L as the total number of input characters, and k as the number of unique domains. Account for URL parsing, expected hash-table costs, and the final bucket scan. Explain why scanning down from the maximum count visits at most n counts and why exact counting requires memory that grows with k.
======================================================================================================================================

Prompt5: write a post on LinkedIn about AI Using good hook and make them do interact communicated

The Result is:I gave AI the same Python problem twice. Both answers produced the same result. Only one gave me tests I could run. 🐍
For an exercise in my AI course, I started with a three-word prompt: “Speed it up.”
The task was to find two numbers in a list that add up to a target. The AI replaced two nested loops with a Python dictionary, bringing the search down to O(n) time on average.
On my second try, I gave the AI a role: “Act as a Python code reviewer.” Then I specified what I wanted to verify. What happens if the list is empty? If there’s no matching pair? If the same number appears twice?
My favorite test was also the simplest. With a target of 6, [3, 3] should succeed and [3] should fail. It takes two separate entries to make that sum, even when their values match.
Both prompts led to the same algorithm. The second gave me a way to check whether the code actually did what I meant.
If you could add just one sentence to “Speed it up” before handing your code to AI, what would you write?
#PromptEngineering #Python #SoftwareEngineering
==============================================================================================================================

The Enhance Prompt5: You are  a good writer in LinkedIn. And I am an engineer. I want to know you my career as AI engineer and Python backend. So I want to make a post on LinkedIn that gives my audience about AI as my experience. So you must write information about my experience in AI and my career. So you have to have reference when I say to you. Also I need to evaluate your post if it suitable for me

The Result is: “Speed it up” got me a faster Python function. My second prompt gave me a way to check whether I could trust the change.
I’m a Python backend developer building my experience in AI engineering. In a recent AI course exercise, I gave a model a function that finds two numbers in a list that add up to a target. It replaced two nested loops with a dictionary, bringing the search down to O(n) time on average.
Then I asked the model to review the code as a Python engineer and write tests for the cases I cared about. My favorite was a pair of examples you can check in your head. If the target is 6, [3, 3] should return two indices. [3] should return None. That tiny test captures a requirement that’s easy to miss: the function needs two separate entries, even when their values match.
I’ve been working through a similar question on a cloud proposal project. A model can draft a technical proposal, but how do I check whether it reflects the client’s requirements? One rule I put in the prompt was to mark an unconfirmed cost as “Quote required.” That gives the reviewer a specific item to follow up on.
That’s where my backend experience shapes how I work with AI. I start by asking myself, “What example would tell me this output is wrong?”
What’s one test or review question you use before trusting AI-generated work? I’d love to hear an example from your field.
#AIEngineering #Python #BackendDevelopment
Is this post suitable for you?
Yes. It introduces you as a Python backend developer and shows how you’re building AI engineering experience through two concrete tasks. The proposal example is especially relevant to your career because it shows you thinking beyond code generation to how someone will review and use the output.
Reference basis: The technical details come from your two_sum course exercise and the proposal-generation prompt you developed from five Digital Future samples. The post keeps client names private and describes the proposal work as prompt design. Its main trade-off is that it assumes some familiarity with Python, though the two short lists make the central example accessible.
=================================================================================================================================

