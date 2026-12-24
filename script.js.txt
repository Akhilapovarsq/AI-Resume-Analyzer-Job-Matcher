
const resumeFile = document.getElementById("resumeFile");
const browseBtn = document.getElementById("browseBtn");
const dropArea = document.getElementById("dropArea");
const resumeForm = document.getElementById("resumeForm");

browseBtn.addEventListener("click", () => {
    resumeFile.click();
});

resumeFile.addEventListener("change", () => {
    if (resumeFile.files.length > 0) {
        document.getElementById("fileName").textContent =
            resumeFile.files[0].name;
    }
});

// Drag and drop
dropArea.addEventListener("dragover", (e) => {
    e.preventDefault();
    dropArea.style.background = "#eeecff";
});

dropArea.addEventListener("dragleave", () => {
    dropArea.style.background = "#f8f7ff";
});

dropArea.addEventListener("drop", (e) => {
    e.preventDefault();
    dropArea.style.background = "#f8f7ff";

    if (e.dataTransfer.files.length) {
        resumeFile.files = e.dataTransfer.files;
        document.getElementById("fileName").textContent =
            resumeFile.files[0].name;
    }
});

// Skill database
const skillDatabase = [
    "python", "java", "javascript", "html",
    "css", "react", "node.js", "sql",
    "mongodb", "machine learning",
    "deep learning", "flask", "django",
    "data science", "excel", "aws",
    "communication", "git", "c++",
    "typescript", "docker"
];

resumeForm.addEventListener("submit", async (e) => {
    e.preventDefault();

    const file = resumeFile.files[0];
    const jobDescription =
        document.getElementById("jobDescription").value;

    if (!file) {
        alert("Please upload your resume!");
        return;
    }

    const extension = file.name.split(".").pop().toLowerCase();

    if (!["pdf", "docx", "txt"].includes(extension)) {
        alert("Please upload a PDF, DOCX or TXT file.");
        return;
    }

    if (file.size > 5 * 1024 * 1024) {
        alert("File size must be less than 5 MB.");
        return;
    }

    document.getElementById("loading").classList.remove("hidden");
    document.getElementById("results").classList.add("hidden");

    try {
        let resumeText = "";

        if (extension === "txt") {
            resumeText = await file.text();
        } else {
            // PDF and DOCX require backend processing.
            throw new Error(
                "Connect the Flask backend to analyze PDF and DOCX files."
            );
        }

        const resumeLower = resumeText.toLowerCase();
        const jobLower = jobDescription.toLowerCase();

        const detectedSkills = skillDatabase.filter(skill =>
            resumeLower.includes(skill)
        );

        const requiredSkills = skillDatabase.filter(skill =>
            jobLower.includes(skill)
        );

        const missingSkills = requiredSkills.filter(skill =>
            !detectedSkills.includes(skill)
        );

        const matchedSkills = requiredSkills.filter(skill =>
            detectedSkills.includes(skill)
        );

        const score = requiredSkills.length
            ? Math.round(
                matchedSkills.length / requiredSkills.length * 100
              )
            : 0;

        showResults(
            score,
            detectedSkills,
            missingSkills,
            requiredSkills
        );

    } catch (error) {
        alert(error.message);
    } finally {
        document.getElementById("loading").classList.add("hidden");
    }
});

function showResults(score, skills, missing, required) {
    document.getElementById("score").textContent = score + "%";

    document.getElementById("scoreCircle").style.borderColor =
        score >= 70 ? "#16a36a" :
        score >= 40 ? "#e4a126" : "#e05252";

    const skillsList = document.getElementById("skillsList");
    const missingList = document.getElementById("missingSkills");

    skillsList.innerHTML = "";
    missingList.innerHTML = "";

    skills.forEach(skill => {
        const span = document.createElement("span");
        span.className = "skill";
        span.textContent = skill;
        skillsList.appendChild(span);
    });

    missing.forEach(skill => {
        const span = document.createElement("span");
        span.className = "skill missing";
        span.textContent = skill;
        missingList.appendChild(span);
    });

    if (!skills.length) {
        skillsList.textContent = "No skills detected.";
    }

    if (!missing.length) {
        missingList.textContent = "No missing skills detected.";
    }

    const recommendations = document.getElementById("recommendations");
    recommendations.innerHTML = "";

    const messages = [];

    if (missing.length) {
        messages.push("Learn these missing skills: " + missing.join(", "));
    }

    if (score < 50) {
        messages.push("Improve your resume according to the job description.");
    } else {
        messages.push("Highlight your relevant skills and achievements.");
    }

    messages.push("Use clear headings and measurable achievements.");

    messages.forEach(message => {
        const li = document.createElement("li");
        li.textContent = message;
        recommendations.appendChild(li);
    });

    document.getElementById("results").classList.remove("hidden");
    document.getElementById("results").scrollIntoView({
        behavior: "smooth"
    });
}

function resetAnalyzer() {
    resumeForm.reset();

    document.getElementById("fileName").textContent =
        "PDF, DOCX or TXT";

    document.getElementById("results").classList.add("hidden");

    window.location.hash = "analyzer";
}
