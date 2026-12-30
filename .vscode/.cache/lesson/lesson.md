# Lesson: 11: Guest List Checker

Cheat concern: medium

## Estimated time

~35 minutes

## Goal

Write a C# program that checks whether a typed name is on a guest list, ignoring extra spaces and capital letters.

## Concepts

String variables, Trim() and ToLower(), comparing strings, combining checks with || (or), and if / else.

## Instructions (step by step)

Lesson: Guest List Checker. The student writes a C# program that checks whether a typed name is on a guest list, ignoring extra spaces and capital letters.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. The guest list. The student creates three string variables with the names from the assignment. A list or array is not needed yet.
3. Ask and clean. The student asks for a name and cleans it with Trim() and ToLower(), as in assignment 10. A yellow warning about a possible null value after Console.ReadLine is fine for now.
4. Check against three names. New idea: || means "or", so one if can check several things. Show the weekend example. Each side of || needs a full comparison. An if / else if chain is fine too. The guest names have capitals in the code, so they need ToLower() in the comparison as well.
5. Answer. The welcome message shows the cleaned name, so a small first letter such as "bob" is right here.
6. Test it. Have the student try every guest, one in odd capitals, one with spaces, and one name that is not on the list.
7. Explain it. Ask the student, in their own words, how the check works for three names, and why the guest names are converted to lowercase too.

Common mistakes: comparing a lowercase name with "Alice" so it never matches, writing name == "a" || "b" without the second comparison, && where || is needed, a separate if / else for each guest so that "Sorry" shows several times.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Critical Thinking**: Decide which names to test so that you know the list works for every guest and turns others away. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Create the guest list**
   Student must show: Three string variables hold the three guest names from the assignment.
3. **Ask for a name and clean it**
   Student must show: The program asks for a name and uses Trim() and ToLower() on it before comparing.
4. **Check the list**
   Student must show: The typed name is compared with all three guests, also converted to lowercase, and exactly one message shows: the welcome with the name, or the sorry message.
5. **Test guests and strangers**
   Student must show: The student ran it with every guest, with odd capitals and spaces, and with a name that is not on the list.
6. **Explain it**
   Student must show: The student explains in their own words how the check works for three names, and why the guest names are converted to lowercase too.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 6 done · about 30 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 25 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 20 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 10 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 5 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### || means or

```csharp
string day = "Sunday";
if (day == "Saturday" || day == "Sunday")
    Console.WriteLine("Weekend");
else
    Console.WriteLine("Weekday");
```

### Cleaning and storing

```csharp
string typed = "  Green ";
string color = typed.Trim();
Console.WriteLine(color.Length);
```

### Same letters, different capitals

```csharp
string saved = "Oslo";
Console.WriteLine(saved == "oslo");
Console.WriteLine(saved.ToLower() == "oslo");
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
