<img src="assets/banner.png" alt="Mohamed Fahmy, Software Developer" width="100%" />

# Hi, I'm Mohamed.

I'm a software engineer in Cairo, two years into building mobile apps and now moving deliberately to the backend. I work on both sides of a product: the client that people touch and the API behind it. The part of the work I wanted to get better at stopped being the screen. It became what an endpoint is allowed to return, who is allowed to ask for it, and what the data looks like once a second person touches it.

---

## The path I'm on

I'm deepening the server side deliberately, and I'm not pretending that part is finished.

.NET first, because it's where the parts that matter are hardest to fake: C#, ASP.NET Core, EF Core and SQL Server, a relational schema with migrations behind it, and a request pipeline I can explain line by line instead of trusting.

Node and Express second, for the other shape of the same job: MongoDB, a document model, and a smaller stack where the query sits in the open instead of behind an abstraction.

Where it's going: I want to be the person who takes a service from a schema to something running that another team can depend on. That's the job I'm working toward, and I'd rather say it plainly than sound like I'm already there.

## Where I come from

Two years of Flutter and Dart came first, and I don't treat that as the part before the real work. Bloc, Provider and GetX taught me what state does when a screen rebuilds at the wrong moment. Integrating REST APIs from the client side taught me what a bad response shape costs the person on the other end of it. The Flutter apps on my GitHub are the record of those two years.

I also teach Flutter at NTI, in classes of about twenty students, which is where I found out that I only really understand something once I have to explain it to someone else.

So the honest reason I ended up on the backend is not that I stopped liking the app. It's that after two years of consuming APIs, I wanted to be the one deciding what they return.

## How I build

I start from the boundaries. Who can call this, what can they see, and what happens when they ask for something that isn't theirs comes before the first endpoint, because it's the decision that is expensive to add later.

Then the tests that pin the boundary down: the token that shouldn't work, the row that belongs to someone else, the body that is missing a field. A test that would still pass with the check deleted isn't a test.

Then the README, written for someone who has never seen the repository: how to run it, what every environment variable is for, what each endpoint does and who may call it. If someone has to ask me how to start it, I didn't finish.

And I leave the limitation written down. Everything I've shipped has something I know is wrong and haven't fixed yet. Writing it down is cheaper than letting someone else find it.

## Featured work

- [TaskManager](https://github.com/MohmedFahmy/TaskManager): a .NET 8 task API with JWT and refresh-token rotation, per-user isolation and 17 tests.
- [lsat_update](https://github.com/MohmedFahmy/lsat_update): the backend of my graduation project, with trains, offers and seat bookings on MongoDB.
- [Graduation-Project](https://github.com/MohmedFahmy/Graduation-Project): the Flutter client for that same system.

## Technologies

<p align="center">
  <img src="https://img.shields.io/badge/C%23-239120?style=flat" alt="C#" />
  <img src="https://img.shields.io/badge/.NET_8-512BD4?style=flat&logo=dotnet&logoColor=white" alt=".NET 8" />
  <img src="https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat" alt="ASP.NET Core" />
  <img src="https://img.shields.io/badge/EF_Core-512BD4?style=flat" alt="EF Core" />
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat" alt="SQL Server" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white" alt="Flutter" />
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=MohmedFahmy&show_icons=true&theme=default&hide=issues" height="150" alt="GitHub stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=MohmedFahmy&layout=compact&theme=default&hide=jupyter%20notebook&langs_count=6" height="150" alt="Most used languages" />
</p>

## Skills

<p align="center"><b>Backend</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/C%23-239120?style=flat" alt="C#" />
  <img src="https://img.shields.io/badge/.NET_8-512BD4?style=flat&logo=dotnet&logoColor=white" alt=".NET 8" />
  <img src="https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat" alt="ASP.NET Core" />
  <img src="https://img.shields.io/badge/EF_Core-512BD4?style=flat" alt="EF Core" />
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat" alt="SQL Server" />
  <img src="https://img.shields.io/badge/Oracle-C74634?style=flat" alt="Oracle" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/REST_API-009688?style=flat" alt="REST API" />
  <img src="https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white" alt="JWT" />
</p>

<p align="center"><b>Mobile</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/Bloc-2A2D34?style=flat" alt="Bloc" />
  <img src="https://img.shields.io/badge/Provider-4285F4?style=flat" alt="Provider" />
  <img src="https://img.shields.io/badge/GetX-8E44AD?style=flat&logo=getx&logoColor=white" alt="GetX" />
  <img src="https://img.shields.io/badge/Clean_Architecture-3949AB?style=flat" alt="Clean Architecture" />
  <img src="https://img.shields.io/badge/OOP-555555?style=flat" alt="OOP" />
  <img src="https://img.shields.io/badge/Design_Patterns-555555?style=flat" alt="Design Patterns" />
  <img src="https://img.shields.io/badge/Dio%2FREST-0175C2?style=flat" alt="Dio/REST" />
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat&logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Sqflite-003B57?style=flat" alt="Sqflite" />
  <img src="https://img.shields.io/badge/Responsive_UI-6C63FF?style=flat" alt="Responsive UI" />
  <img src="https://img.shields.io/badge/Figma_to_UI-F24E1E?style=flat&logo=figma&logoColor=white" alt="Figma to UI" />
</p>

<p align="center"><b>Tools</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white" alt="GitHub" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Swagger-85EA2D?style=flat&logo=swagger&logoColor=black" alt="Swagger" />
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=flat&logo=postman&logoColor=white" alt="Postman" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat" alt="AWS" />
</p>

<p align="center"><b>Languages</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/C%23-239120?style=flat" alt="C#" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat" alt="SQL" />
</p>

---

## Currently

Testing, and the parts around the code: configuration and secrets in the right place, CI running the build and the tests on every pull request, and getting an API deployed instead of leaving it on localhost.

---

## Get in touch

- [LinkedIn](https://www.linkedin.com/in/mohamedfahmy00/)
- [Email](mailto:mohammedfahmy130@gmail.com)
- [GitHub](https://github.com/MohmedFahmy)

What I've built is on the pinned repositories below.
