<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Off-Campus Opportunities Portal</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f4f6f9;
            color: #333;
        }

        header {
            background-color: #1a73e8;
            color: white;
            padding: 2rem 1rem;
            text-align: center;
        }

        header h1 {
            font-size: 2.2rem;
            margin-bottom: 0.5rem;
        }

        .container {
            max-width: 1100px;
            margin: 2rem auto;
            padding: 0 1rem;
        }

        .search-bar {
            display: flex;
            gap: 10px;
            margin-bottom: 2rem;
            justify-content: center;
        }

        .search-bar input {
            width: 70%;
            padding: 12px 16px;
            border: 1px solid #ccc;
            border-radius: 6px;
            font-size: 1rem;
        }

        .search-bar button {
            padding: 12px 24px;
            background-color: #1a73e8;
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-size: 1rem;
            font-weight: bold;
        }

        .search-bar button:hover {
            background-color: #1557b0;
        }

        .jobs-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 1.5rem;
        }

        .card {
            background: white;
            padding: 1.5rem;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
            border-left: 5px solid #1a73e8;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .card-header {
            margin-bottom: 1rem;
        }

        .badge {
            display: inline-block;
            background-color: #e8f0fe;
            color: #1a73e8;
            padding: 4px 8px;
            border-radius: 4px;
            font-size: 0.85rem;
            font-weight: bold;
            margin-bottom: 8px;
        }

        .badge.internship {
            background-color: #e6f4ea;
            color: #137333;
        }

        .card h3 {
            font-size: 1.25rem;
            margin-bottom: 0.3rem;
        }

        .company {
            color: #5f6368;
            font-weight: 500;
            margin-bottom: 0.5rem;
        }

        .details {
            font-size: 0.9rem;
            color: #666;
            margin-bottom: 1rem;
        }

        .apply-btn {
            display: inline-block;
            text-align: center;
            background-color: #1a73e8;
            color: white;
            text-decoration: none;
            padding: 10px;
            border-radius: 5px;
            font-weight: bold;
            transition: background 0.2s;
        }

        .apply-btn:hover {
            background-color: #1557b0;
        }
    </style>
</head>
<body>

    <header>
        <h1>Off-Campus Careers Portal</h1>
        <p>Khojin Apni Dream Job Aur Internship Opportunities</p>
    </header>

    <div class="container">
        <!-- Search Section -->
        <div class="search-bar">
            <input type="text" placeholder="Job title, skill, ya company search karein...">
            <button>Search</button>
        </div>

        <!-- Job Cards Grid -->
        <div class="jobs-grid">
            
            <!-- Opportunity 1 -->
            <div class="card">
                <div class="card-header">
                    <span class="badge internship">Internship</span>
                    <h3>Software Engineer Intern</h3>
                    <div class="company">Google</div>
                    <div class="details">
                        📍 Remote / Bengaluru<br>
                        🎓 Batch: 2025 / 2026<br>
                        💰 Stipend: ₹50,000 / month
                    </div>
                </div>
                <a href="#" class="apply-btn">Apply Now</a>
            </div>

            <!-- Opportunity 2 -->
            <div class="card">
                <div class="card-header">
                    <span class="badge">Full-Time</span>
                    <h3>Associate Software Developer</h3>
                    <div class="company">TCS (NQT Off-Campus)</div>
                    <div class="details">
                        📍 Across India<br>
                        🎓 Batch: 2024 / 2025<br>
                        💰 CTC: 3.6 LPA - 7 LPA
                    </div>
                </div>
                <a href="#" class="apply-btn">Apply Now</a>
            </div>

            <!-- Opportunity 3 -->
            <div class="card">
                <div class="card-header">
                    <span class="badge internship">Internship</span>
                    <h3>Frontend Web Developer</h3>
                    <div class="company">Startup Technologies</div>
                    <div class="details">
                        📍 Work From Home<br>
                        🎓 Batch: Any Graduate<br>
                        💰 Stipend: ₹15,000 / month
                    </div>
                </div>
                <a href="#" class="apply-btn">Apply Now</a>
            </div>

            <!-- Opportunity 4 -->
            <div class="card">
                <div class="card-header">
                    <span class="badge">Full-Time</span>
                    <h3>Data Analyst</h3>
                    <div class="company">Accenture</div>
                    <div class="details">
                        📍 Hyderabad / Pune<br>
                        🎓 Batch: 2024 Passouts<br>
                        💰 CTC: 4.5 LPA
                    </div>
                </div>
                <a href="#" class="apply-btn">Apply Now</a>
            </div>

        </div>
    </div>

</body>
</html>
