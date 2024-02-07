# Bursary Management Application

We are tasked to build a bursary management application. The financial calendar year runs from 1st March to the end of February the following year. BBD allocates a fixed amount of money every year and distributes a portion of it to different universities. The universities use the money to sponsor deserving students from engineering and computer science faculties, while keeping their budget in mind.

---

## Features to keep in mind: 

<table>
  <tr>
    <th>Feature</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>3 layer architecture style</td>
    <td>The application is divided into three layers: presentation, business, and data.</td>
  </tr>
  <tr>
    <td>Stack</td>
    <td>The application uses SQL Database, JAVA/C#, and HTML/CSS as the main technologies.</td>
  </tr>
</table>

<br/>

## Student 

- Selected students should have age cap of 35 and South African
- Must be black /colored/ Indian

## Universities 

- If a university applies, then BBD selects which one to take
- With rejection, you need to give a rejection
- Should be able to submit their selected students, in that transcripts, budget (max R125000 PER
STUDENT), personal documents
- If someone is in their last year and is doing well, they may get employment offers for grad
program.
- For if university runs out of funds, the system should not allow submit more bursary applicants
System
- From Admin side. Should be able to add institutions
- From Admin side should bursar students keep track of the bursar
- CRON job to rest funds every year
- If systems sharing a database, we need system with different permissions
- The system should automatically distribute fund equally to all institution and allow the
administrator to adjust the distribution
- Can’t changing funding amount for the current Financial year
- If financial calendar changes should be able to change it in the system easily
- Consider protecting against SQL injections

## System

- From Admin side. Should be able to add institutions
- From Admin side should bursar students keep track of the bursar
- CRON job to rest funds every year
- If systems sharing a database, we need system with different permissions
- The system should automatically distribute fund equally to all institution and allow the
administrator to adjust the distribution
- Can’t changing funding amount for the current Finacial year
- If financial calendar changes should be able to change it in the system easily
- Consider protecting against SQL injections