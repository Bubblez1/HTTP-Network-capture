ROCKVIEW UNIVERSITY
Department of Computer Science
Student Name: Bernice Mafu
Student NUmber: 2022044985
Course Code: ICT414
Course Title: Information Security
Examination Type: Final Practical
Intake: January Intake
Term: 3
Duration: 3 Days
Total Marks: 100 (+10 Bonus)
Submission: GitHub Repository

PRACTICAL TITLE: WIRESHARK NETWORK ANALYSIS PRACTICAL

TASK: Analyze a Simple HTTP Request Using Wireshark

Capture live network traffic for 1–2 minutes.

Visit the website www.rocktv.app

Recommended filters:

http

ip.addr == <your IP>

FIndings

http = GET / sucess.txt?ipv4 HTTP/1.1
=HTTP/1.1 200 OK (text/plain)
= GET / HTTP/1.1
= HTTP/1.1 302 FOund (text/html)

ip.addr == 192.168.114.249
=GET /sucess.txt?ipv4 HTTP/1.1
