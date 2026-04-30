def show_intro():
    print("\nPHISHING AWARENESS TRAINING MODULE")
    print("Learn how to identify and avoid phishing attacks.\n")


def phishing_info():
    print("\nWhat is Phishing?")
    print("Phishing is a cyber attack where attackers trick users into giving sensitive data.\n")


def email_tips():
    print("\nHow to Identify Phishing Emails:")
    print("Suspicious sender email")
    print("Spelling mistakes")
    print("Urgent or threatening messages")
    print("Unknown attachments or links\n")


def website_tips():
    print("\nHow to Detect Fake Websites:")
    print("Check HTTPS in URL")
    print("Verify domain name")
    print("Avoid clicking unknown links")
    print("Look for security certificate\n")


def social_engineering():
    print("\nSocial Engineering Tactics:")
    print("Impersonation of trusted organizations")
    print("Fear-based messages")
    print("Fake offers or rewards")
    print("Urgent action requests\n")


def prevention():
    print("\nPrevention Tips:")
    print("Do not share personal information")
    print("Use strong passwords")
    print("Enable 2FA")
    print("Verify before clicking links\n")


def real_examples():
    print("\nReal-World Examples:")
    print("Fake bank email asking for login details")
    print("Lottery scam messages")
    print("Fake job offers")
    print("OTP fraud messages\n")


def quiz():
    score = 0

    print("\nQuiz Time\n")

    q1 = input("1. Is an email with urgent message asking for password safe? (yes/no): ")
    if q1.lower() == "no":
        score += 1

    q2 = input("2. Is HTTPS important for website safety? (yes/no): ")
    if q2.lower() == "yes":
        score += 1

    q3 = input("3. Should you click unknown links? (yes/no): ")
    if q3.lower() == "no":
        score += 1

    print("\nYour Score:", score, "/ 3")


def main():
    show_intro()
    phishing_info()
    email_tips()
    website_tips()
    social_engineering()
    prevention()
    real_examples()
    quiz()


main()
