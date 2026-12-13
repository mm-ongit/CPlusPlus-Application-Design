Assignment 10 - Module 12

"Research one AI system or product that uses C++. Identify what C++ contributes to the system. Then add a performance-focused feature to your application or explain where C++ would be valuable if your application became much larger."
------------------------------------------------------------------------------------------------------
Resubmission
------------

PyTorch is an open-source deep learning framework developed by Meta used to prototype new architectures and build neural network models. It offers several specialized libraries and tools, allowing rapid iteration of models for natural language processing, computer vision and other AI tasks. Leveraging the ease of use of Python and its ecosystem, PyTorch is widely used in research environments, where data and methods may change quickly and frequently.

PyTorch powers geospatial computer vision initiatives at IBM, natural language processing at Duolingo, and research and model training at OpenAI.

Though its interface is Python, PyTorch’s primary data structures, tensors, and mathematical operations themselves are implemented in C++ (and Nvidia’s CUDA for GPU acceleration). This allows developers to make use of standard features of Python like loops/functions (etc.), modules, and debugging tools while handing off the expensive matrix calculus and memory management required for deep learning to C++’s underlying hardware level access. Additionally, PyTorch offers bindings and an API for C++ 17 that allow developers to create and deploy models without the use of Python at all.


---------------------------------------------------------------------------------------------------------------

If my program were to become larger I can imagine a version of the product that could ingest all relationship data in order to find and suggest connections between contacts thhrough sentiment analysis and other means. For example, Charm could point out that Contact A and Contact B both worked at Big Corporation C but are now freelancers and suggest inviting them both out for dinner/bowling/video games/running/power point parties to network - whichever activity is likeliest to result in building and enriching connections based on what Charm and its users know about those in their networks.

It turns out that functionalities of the kind described above are available in major CRM platforms like Salesforce and HubSpot. These systems cross-reference business data with publicly available sources to build profiles of individuals and organizations and map relationships between entities. They can infer missing and incomplete data, rank leads by likelihood to convert, and provide strategies for successfully guiding contacts through the sales process. Salesforce products are designed for large businesses with hundreds and thousands of employees, while HubSpot targets smaller businesses and teams. Recently I discovered HubSpot’s founder Dharmesh Shah is working on a new project called YouSpot that is effectively an advanced version of my program Charm. It is a versatile tool targeted to individuals and one-person businesses looking to organize relationships and optimally exercise them to maximize profits and mobility. It has the pattern recognition and relationship mapping abilities of the larger CRM systems mentioned but is flexible enough to be used in diverse situations from consultants managing clients to job seekers organizing networking efforts. 

Regardless of audience, all of the tools previously mentioned utilize AI for sentiment analysis and communications generation that can greatly streamline the process of building social and professional networks. However, caution must be exercised. Making note of what everyone you know does for a living is either charming or smells of manipulation, depending on who you ask. This kind of functionality could quickly and easily veer into surveillance and social engineering, especially at scale.