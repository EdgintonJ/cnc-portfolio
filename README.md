CNC Programming Portfolio
Jordan Edginton | CNC Machinist/Programmer
Current Status: Machine Tool Technology Student, Napa Valley College
Contact: jordanedgintonracing@gmail.com
Location: Napa, CA

About This Portfolio
This repository documents my CNC programming projects completed as part of my Machine Tool Technology training at Napa Valley College. All programs were hand-coded to demonstrate fundamental understanding of G-code, toolpath strategies, and machining principles.
Skills Demonstrated:

Hand-coded G-code programming (Fanuc control)
Multi-tool operation planning and coordination
Parametric programming with variables and conditional logic
Blueprint reading and GD&T interpretation
Setup strategy and work coordinate system management
Feeds/speeds calculation from first principles
Process documentation and technical writing


Featured Projects
Project 01: Penny Top - Multi-Tool Precision Part
Complexity: Advanced
Tools: 7 tools (face mill, end mills, drills, drill mill)
Lines of Code: 2,300+
Key Features:

Multi-tool coordination with proper tool changes
Cutter compensation (G41/G42) for profile work
Two-sided machining with work coordinate systems
Complex contours with arcs and transitions
Manual feed/speed calculations for all operations

View Code | View Documentation | View Photos

Project 02: NIMS Complex Contour
Complexity: Intermediate
Tools: 9 tools (shell mill, end mills, drills, drill mill)
Key Features:

Complex profile with circular and arc interpolation
Slot machining with proper entry/exit strategy
Drilling operations with multiple hole sizes
Two-sided operation with part flip
Chamfering with drill mill

View Code | View Documentation

Project 03: Parametric Material-Adaptive Program
Complexity: Advanced
Tools: 7 tools with calculated parameters
Key Features:

Variable-based programming: Uses macro variables for all parameters
Automatic speed calculation: #171 = [900 * 3.82 / [3/8]] (SFM to RPM)
Automatic feed calculation: #181 = [#171 * 0.001 * 2] (chipload formula)
Material-dependent logic: Conditional coolant control based on material
Adaptive code: Single program works for aluminum or plastic

This demonstrates:

Understanding of cutting theory and formulas
Advanced G-code programming techniques
Reusable, maintainable code structure
Computer Science principles applied to CNC

View Code | View Documentation

Technical Capabilities
Programming Skills

G-code: Hand-coded programs for Haas (Fanuc) controls
Parametric programming: Variables, conditional logic, formula implementation
Canned cycles: G81 (drilling), G82 (spot drilling), G83 (peck drilling)
Interpolation: G02/G03 circular, G01 linear
Compensation: G41/G42 cutter compensation, tool length compensation
Coordinate systems: G54-G59 work offset management

Machining Knowledge

Blueprint reading and GD&T interpretation
Setup and work holding strategies
Tool selection and feeds/speeds calculation
Material properties and machining characteristics
Process planning and operation sequencing
Quality control and dimensional verification

Equipment Experience

CNC Mills: Haas VF-2 (1997), Haas Mini-Mill
Manual Equipment: Lathes (threading operations), manual mills
Measurement: Micrometers, calipers, depth gauges, bore gauges

CAD/CAM

CAD: AutoCAD (2D drafting), Autodesk Inventor (3D modeling), Fusion 360
CAM: Currently learning Fusion 360 CAM toolpath generation
Documentation: Technical drawings, setup sheets, operation plans


Project Documentation Standards
Each project includes:

✅ Complete G-code with inline comments
✅ Technical drawings (where applicable)
✅ Setup sheets and operation planning
✅ Process notes and lessons learned
✅ Photos of finished parts (when available)
✅ README with project overview and technical details


Education & Training
Machine Tool Technology | Napa Valley College | In Progress (Expected 2027)

Currently in Semester 2 of 4-semester program
Focus: CNC programming, manual machining, precision measurement
Completed 3 of 4 CNC projects ahead of curriculum schedule

Bachelor of Science in Computer Science | Sonoma State University | 2022

Strong foundation in algorithm design and systematic problem-solving
Programming experience translates directly to G-code logic

Associates in Digital Design Graphics Technology | Napa Valley College | 2018

Proficient in Autodesk AutoCAD, Inventor, 3DS Max
Technical drawing and 3D modeling experience


Certifications
Haas CNC Mill Operator Certification (In Progress)

Completed online coursework (November 2025)
Hands-on testing scheduled

NIMS Certifications (Planned)

Will pursue Level I certifications upon program completion


Why Hand-Coding?
While CAM software is essential for production efficiency, hand-coding demonstrates:

Deep understanding of what CAM software is actually generating
Troubleshooting ability when CAM output needs optimization
Fundamental knowledge of toolpath strategies and machine logic
Problem-solving skills for unusual constraints or legacy equipment
Foundation for CAM mastery - understanding the "why" behind toolpaths

This portfolio shows I can program both ways: by hand when needed for understanding or optimization, and with CAM for production efficiency.

Repository Structure
cnc-portfolio/
├── README.md (this file)
├── 01-penny-top-O1203/
│   ├── README.md
│   ├── code/
│   │   └── O1203.nc
│   ├── drawings/
│   ├── photos/
│   └── docs/
├── 02-nims-contour-O1126/
│   ├── README.md
│   ├── code/
│   │   └── O1126.nc
│   ├── photos/
│   └── docs/
├── 03-parametric-O1120/
│   ├── README.md
│   ├── code/
│   │   └── O1120.nc
│   └── docs/
└── resources/
    ├── feeds-speeds-reference.md
    └── g-code-reference.md

Current Focus
Learning: Fusion 360 CAM toolpath generation (completing tutorials)
In Progress: Semester 2 manual machining projects (threading operations)
Next Project: Lathe dead-center project (semester 4)
Long-term: 5-axis programming for complex geometries

Contact
Email: jordanedgintonracing@gmail.com
Phone: (707) 815-0505
Location: Napa, CA
Available for CNC programming positions, machining apprenticeships, or internship opportunities in the Bay Area / Napa Valley region.

About Me
I combine a Computer Science background with hands-on machining training to bring a systematic, analytical approach to CNC programming. I'm passionate about precision manufacturing and eager to apply both my technical skills and problem-solving abilities in a production environment.
My goal is to become a skilled CNC programmer who understands both the fundamentals of machining and modern CAM techniques, capable of troubleshooting complex programs and optimizing manufacturing processes.

Last Updated: February 2026
Note: This portfolio is actively maintained and updated as new projects are completed. Check back regularly for new additions.
