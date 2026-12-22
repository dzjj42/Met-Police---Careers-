



<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Metropolitan Police | Recruitment</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: ;
    color: #003399;
}

header {
    background: #101e35;
    color: white;
    padding: 25px 8%;
    border-bottom: 5px solid #2476c9;
}

header h1 {
    margin: 0;
    font-size: 25px;
    letter-spacing: 1px;
}

header p {
    margin: 8px 0 0;
    color: #c5d1df;
    font-size: 13px;
}

.container {
    max-width: 1050px;
    margin: 40px auto;
    padding: 0 20px;
}

.panel {
    background: white;
    padding: 35px;
    border-radius: 6px;
    box-shadow: 0 3px 15px rgba(0,0,0,0.06);
}

h2 {
    margin-top: 0;
    font-size: 23px;
    color: #172b49;
}

.subtitle {
    color: #697586;
    font-size: 14px;
    margin-bottom: 30px;
}

.info-row {
    display: grid;
    grid-template-columns: 260px 1fr;
    padding: 17px 0;
    border-bottom: 1px solid #e8ebef;
    line-height: 1.5;
}

.info-row strong {
    color: #303b4a;
}

.ocu-card {
    margin-top: 30px;
    border: 1px solid #e0e5eb;
    border-radius: 5px;
    padding: 22px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
}

.ocu-card h3 {
    margin: 0 0 8px;
    color: #172b49;
}

.ocu-card p {
    margin: 0;
    color: #6b7685;
    font-size: 14px;
}

.apply-btn {
    background: #2476c9;
    color: white;
    border: none;
    padding: 12px 27px;
    border-radius: 4px;
    font-weight: bold;
    cursor: pointer;
    font-size: 14px;
    transition: 0.2s;
}

.apply-btn:hover {
    background: #15599f;
}

.application {
    display: none;
}

.back-btn {
    background: none;
    border: none;
    color: #2476c9;
    cursor: pointer;
    font-size: 14px;
    padding: 0;
    margin-bottom: 25px;
}

.form-group {
    margin-bottom: 22px;
}

label {
    display: block;
    font-size: 14px;
    font-weight: bold;
    margin-bottom: 9px;
    color: #303b4a;
}

input, textarea {
    width: 100%;
    padding: 13px;
    border: 1px solid #ccd3dd;
    border-radius: 4px;
    font-family: Arial, sans-serif;
    font-size: 14px;
    outline: none;
}

input:focus, textarea:focus {
    border-color: #2476c9;
    box-shadow: 0 0 0 2px rgba(36,118,201,0.10);
}

textarea {
    resize: vertical;
    min-height: 130px;
}

.submit-btn {
    background: #2476c9;
    color: white;
    width: 100%;
    padding: 15px;
    border: none;
    border-radius: 4px;
    font-size: 15px;
    font-weight: bold;
    cursor: pointer;
}

.submit-btn:hover {
    background: #15599f;
}

.submit-btn:disabled {
    opacity: 0.6;
    cursor: not-allowed;
}

.message {
    display: none;
    margin-top: 20px;
    padding: 15px;
    border-radius: 4px;
    font-size: 14px;
}

.success {
    background: #e6f5eb;
    color: #176b37;
    border: 1px solid #b9e2c7;
}

.error {
    background: #fceaea;
    color: #a52b2b;
    border: 1px solid #efc4c4;
}

footer {
    text-align: center;
    padding: 25px;
    color: #7b8490;
    font-size: 12px;
}

@media(max-width: 650px) {
    .info-row {
        grid-template-columns: 1fr;
        gap: 7px;
    }

    .ocu-card {
        align-items: flex-start;
        flex-direction: column;
    }

    .panel {
        padding: 22px;
    }
}
</style>
</head>

<body>

<header>
    <h1>METROPOLITAN POLICE</h1>
    <p>Recruitment & Careers | Metropolitan Police Service</p>
</header>

<div class="container">

    <!-- VACANCY PAGE -->

    <div class="panel" id="vacancyPage">

        <h2>Police Constable Recruitment</h2>

        <p class="subtitle">
            Join the Metropolitan Police Service and make a difference
            within London's communities.
        </p>

        <div class="info-row">
            <strong>Vacancy Reference Number</strong>
            <span>22635</span>
        </div>

        <div class="info-row">
            <strong>Number of Vacancies</strong>
            <span>200</span>
        </div>

        <div class="info-row">
            <strong>OCU</strong>
            <span>
               <br>
                AW - Central West Command Unit.<br>
               
            </span>
        </div>

        <div class="info-row">
            <strong>Location(s)</strong>
            <span>Westminister</span>
        </div>

        <div class="info-row">
            <strong>Rank</strong>
            <span>Police Constable</span>
        </div>

        <div class="info-row">
            <strong>Part/Full Time</strong>
            <span>Full Time</span>
        </div>

        <div class="info-row">
            <strong>Hours per Week</strong>
            <span>2 hours per week</span>
        </div>



        <div style="margin-top:35px;">
            <h2 style="font-size:19px;">
                Available Command Unit
            </h2>

            <div class="ocu-card">
                <div>
                    <h3>AW - Central West Command Unit</h3>
                    <p>Police Constable | Full Time</p>
                </div>

                <button class="apply-btn" onclick="openApplication()">
                    APPLY
                </button>
            </div>
        </div>

    </div>

    <!-- APPLICATION PAGE -->

    <div class="panel application" id="applicationPage">

        <button class="back-btn" onclick="backToVacancy()">
            ← Back to vacancies
        </button>

        <h2>Police Constable Application</h2>

        <p class="subtitle">
            AW - Central West Command Unit
            <br>
            Please complete the following application form.
        </p>

        <form id="applicationForm">

            <div class="form-group">
                <label for="firstName">
                    ROLEPLAY First Name:
                </label>

                <input
                    type="text"
                    id="firstName"
                    placeholder="Enter your roleplay first name"
                    required
                >
            </div>

            <div class="form-group">
                <label for="lastName">
                    ROLEPLAY Last Name:
                </label>

                <input
                    type="text"
                    id="lastName"
                    placeholder="Enter your roleplay last name"
                    required
                >
            </div>

            <div class="form-group">
                <label for="discordId">
                    DISCORD ID:
                </label>

                <input
                    type="text"
                    id="discordId"
                    placeholder="Enter your Discord ID"
                    required
                >
            </div>

            <div class="form-group">
                <label for="reason">
                    WHY Do you want to join the Met?
                </label>

                <textarea
                    id="reason"
                    placeholder="Explain why you would like to join the Metropolitan Police Service..."
                    required
                ></textarea>
            </div>

            <button type="submit" class="submit-btn" id="submitBtn">
                SUBMIT APPLICATION
            </button>

        </form>

        <div class="message success" id="successMessage">
            Your application has been successfully submitted.
            Thank you for applying to the Metropolitan Police Service.
        </div>

        <div class="message error" id="errorMessage">
            Something went wrong while submitting your application.
            Please try again.
        </div>

    </div>

</div>

<footer>
    Metropolitan Police Service | Recruitment Portal
    <br><br>
    Roleplay Recruitment System
</footer>

<script>

// =====================================
// DISCORD WEBHOOK
// =====================================

const send_webhook = "https://discord.com/api/webhooks/1585026714189303988/bfVztro4CIY0-yIlcdRECjabmyc9ncASmQj1q30ESAKjaUm2A51iFTCtKIqeOdqsIRP8";


// =====================================
// PAGE NAVIGATION
// =====================================

function openApplication() {

    document.getElementById("vacancyPage").style.display = "none";

    document.getElementById("applicationPage").style.display = "block";

    window.scrollTo(0, 0);

}

function backToVacancy() {

    document.getElementById("applicationPage").style.display = "none";

    document.getElementById("vacancyPage").style.display = "block";

    window.scrollTo(0, 0);

}


// =====================================
// APPLICATION SUBMISSION
// =====================================

document.getElementById("applicationForm")
.addEventListener("submit", async function(event) {

    event.preventDefault();

    const firstName = document.getElementById("firstName").value.trim();

    const lastName = document.getElementById("lastName").value.trim();

    const discordId = document.getElementById("discordId").value.trim();

    const reason = document.getElementById("reason").value.trim();

    const submitBtn = document.getElementById("submitBtn");

    const successMessage = document.getElementById("successMessage");

    const errorMessage = document.getElementById("errorMessage");

    successMessage.style.display = "none";
    errorMessage.style.display = "none";

    if (!firstName || !lastName || !discordId || !reason) {
        errorMessage.innerText = "Please complete all application fields.";
        errorMessage.style.display = "block";
        return;
    }

    if (send_webhook === "ADD_YOUR_DISCORD_WEBHOOK_HERE") {
        errorMessage.innerText = "The Discord webhook has not been configured yet.";
        errorMessage.style.display = "block";
        return;
    }

    submitBtn.disabled = true;
    submitBtn.innerText = "SUBMITTING...";

    // Discord embed

    const payload = {

        username: "MPS",

        embeds: [

            {

                title: "New Police Constable Application",

                description: "A new application has been submitted for AW - Central West Command Unit.",

                color: 0x2476C9,

                fields: [

                    {
                        name: "ROLEPLAY First Name",
                        value: firstName,
                        inline: true
                    },

                    {
                        name: "ROLEPLAY Last Name",
                        value: lastName,
                        inline: true
                    },

                    {
                        name: "DISCORD ID",
                        value: discordId,
                        inline: false
                    },

                    {
                        name: "WHY Do you want to join the Met?",
                        value: reason,
                        inline: false
                    },

                    {
                        name: "OCU",
                        value: "AW - Central West Command Unit",
                        inline: false
                    },

                    {
                        name: "Vacancy Reference",
                        value: "22635",
                        inline: true
                    }

                ],

                footer: {
                    text: "Metropolitan Police | Recruitment Applications"
                },

                timestamp: new Date().toISOString()

            }

        ]

    };

    try {

        const response = await fetch(send_webhook, {

            method: "POST",

            headers: {
                "Content-Type": "application/json"
            },

            body: JSON.stringify(payload)

        });

        if (!response.ok) {
            throw new Error("Webhook request failed.");
        }

        successMessage.style.display = "block";

        document.getElementById("applicationForm").reset();

    } catch (error) {

        errorMessage.innerText =
        "Unable to confirm submission. Please try again or contact recruitment.";

        errorMessage.style.display = "block";

    } finally {

        submitBtn.disabled = false;

        submitBtn.innerText = "SUBMIT APPLICATION";

    }

});

</script>

</body>
</html>
