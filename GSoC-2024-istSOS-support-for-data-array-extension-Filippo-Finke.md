# Final Report

https://github.com/istSOS/istsos-miu/wiki/GSOC-2024-Final-Report


# Proposal
## 1\. Contact details

- Name and surname: Filippo Finke
- Nickname: filippofinke
- Country: Switzerland, Ticino
- Email: filippofinke@protonmail.ch
- Personal blog: [https://blog.filippofinke.ch](https://blog.filippofinke.ch)
- LinkedIn: [https://www.linkedin.com/in/filippofinke/](https://www.linkedin.com/in/filippofinke/)
- GitHub: [https://github.com/filippofinke](https://github.com/filippofinke)
- Website: [https://filippofinke.ch](https://filippofinke.ch)

## 2\. Your idea

### Project title:

istSOS support for data array extension

### Project description:

Extend istSOS to incorporate dataArray support. This extension not only formats each observation entity as a JSON object but also enables the aggregation of multiple Observation entities, thereby reducing the size of requests (e.g., POST) and responses (e.g., GET). dataArray is primarily utilized in SensorThings for two main scenarios: (1) retrieving Observation entities within dataArray, and (2) creating Observation entities using dataArray.

### Current state of the software:

Currently, istSOS does not support the dataArray extension.

### What is the problem to solve:

The lack of dataArray support in istSOS limits the compatibility of the software with SensorThings, which is a widely used standard for IoT data exchange.

### Future developments:

The addition of dataArray support to istSOS will enhance the software's capabilities and make it more versatile and user-friendly. This extension will enable users to work with SensorThings more effectively, allowing them to retrieve and create Observation entities in a more efficient manner. Additionally, the dataArray extension will improve the performance of istSOS by reducing the size of requests and responses, thereby enhancing the overall user experience.

### Expected results:

The project will have support for dataArray extension in istSOS.

## 3\. Timeline

**Community Bonding Period (May 1 - May 26)**

- **Week 1-2 (May 1 - May 12):**

  - Get acquainted with istSOS codebase and architecture.
  - Discuss project details with mentors to refine project goals.
  - Read relevant documentation on dataArray support and its implementation in SensorThings.

- **Week 3-4 (May 13 - May 26):**
  - Set up development environment for istSOS.
  - Explore existing dataArray implementations in similar projects.
  - Establish communication channels for regular updates and discussions with mentors.

**Coding Phase (May 27 - August 19)**

- **Phase 1: Initial Implementation (May 27 - June 17):**

  - Implement basic dataArray support in istSOS.
  - Design data structures and APIs for handling dataArray objects.
  - Test dataArray support with sample data sets.

- **Phase 2: Enhancements and Optimization (June 18 - July 8):**

  - Refactor codebase for better integration of dataArray support.
  - Optimize data aggregation and retrieval methods.
  - Perform comprehensive testing and debugging.

- **Midterm Evaluation (July 8 - July 12):**

  - Prepare midterm evaluation report detailing progress made.
  - Discuss challenges and solutions with mentors.

- **Phase 3: Documentation and User Interface (July 13 - August 5):**

  - Document dataArray support implementation in istSOS.
  - Update user guides and API documentation.
  - Improve user interface for interacting with dataArray objects.

- **Phase 4: Testing and Bug Fixing (August 6 - August 19):**
  - Conduct extensive testing with different data sources and configurations.
  - Address any bugs or issues identified during testing.
  - Ensure compatibility with existing istSOS features.

**Final Week (August 19 - August 26)**

- **Finalization (August 19 - August 23):**

  - Review and finalize codebase.
  - Prepare final project report summarizing accomplishments and challenges faced.
  - Conduct thorough code review with mentors.

- **Submission (August 24 - August 26):**
  - Submit final work product including code, documentation, and reports.
  - Complete final mentor evaluation.
  - Ensure all project requirements are met.

## 4\. Studies

- What is your School and degree?

I am studying Computer Science at SUPSI (University of Applied Sciences and Arts of Southern Switzerland) in Viganello, and I am currently a third-year Bachelor student.

- Would your application contribute to your ongoing studies/degree? If so, how?

Yes, I believe that this application would contribute significantly to my ongoing studies and degree. By participating in the Google Summer of Code with istSOS, I would gain valuable experience working on a real-world project and collaborating with a professional team. This opportunity would allow me to apply the theoretical knowledge and programming skills I have learned in my studies to a practical setting, helping me to further develop my abilities and understanding of software development. Additionally, the mentorship and guidance provided by the project mentors would provide me with invaluable feedback and support, enhancing my learning experience and helping me to achieve my academic and career goals.

## 5\. Programming and GIS

- Computing experience:

I use both macOS and Windows on a daily basis, and I also have experience with Linux, particularly in setting up and managing servers.

I have experience programming with NodeJS, JavaScript, TypeScript HTML, CSS, SQL, Java, Python, Docker, and C/C++ and using Git and GitHub for version control and collaboration on open source projects.

Overall, I am comfortable working with a wide range of tools and technologies, and I am confident in my ability to adapt to new environments quickly.

- GIS experience as a user

I have used a little bit of GIS during the past GSoC.

- GIS programming and other software programming

While I have limited GIS programming experience, I am proficient in several programming languages and have experience with software development, including contributing to open source projects.

- Briefly mention and link to former open source contributions

I have contributed to multiple open source projects, including Stormkit ([https://github.com/stormkit-io/app-stormkit-io](https://github.com/stormkit-io/app-stormkit-io)) and Filebrowser ([https://github.com/filebrowser/filebrowser](https://github.com/filebrowser/filebrowser)). In these projects, I worked on frontend development and adding features and bugfixes, respectively. I have also contributed to other repositories for hot fixes and bug fixes. These experiences have given me valuable experience working with codebases developed by others, collaborating with team members, and using version control tools like Git.

I have also alreday contributed to istSOS, you can find my contributions here:
[https://github.com/istSOS/istsos-miu/pulls?q=is%3Apr+author%3Afilippofinke+is%3Aclosed](https://github.com/istSOS/istsos-miu/pulls?q=is%3Apr+author%3Afilippofinke+is%3Aclosed)

## 6\. GSoC participation

- Have you participated to GSoC before?

Yes, I have participated in GSoC before. In the 2023 edition.

- How many times, which year, which project?

I have partecipated only 1 time in the 2023 edition with the project "Support basic SensorThings API (STA) for istSOS" ([https://summerofcode.withgoogle.com/proposals/details/QII7BFfJ](https://summerofcode.withgoogle.com/proposals/details/QII7BFfJ)).

- Have you applied but were not selected? When?

N/A.

- Have you submitted/will you submit another proposal for this year's
  GSoC to a different org? Which one?

No, I am not planning to submit a proposal to different organizations this year.
