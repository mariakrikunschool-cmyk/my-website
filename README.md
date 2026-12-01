*,
*::before,
*::after {
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    margin: 0;
    font-family: 'Roboto', sans-serif;
    color: #333;
    background-color: #eaeaea;
    font-size: 16px;
    line-height: 1.5;
    overflow-x: hidden;
}

img {
    display: block;
    max-width: 100%;
}

.section-main {
    background-color: #556b2f;
    padding: 48px 20px 40px;
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
}

.section-main-logo {
    width: 160px;
    height: auto;
}

.section-main-title {
    margin-top: 32px;
    margin-bottom: 16px;
    color: #fff;
    font-family: 'Lora', serif;
    font-size: 55px;
    font-weight: 700;
    line-height: 1.15;
}

.section-main-subtitle {
    margin-top: 0;
    margin-bottom: 36px;
    color: #fff;
    font-size: 22px;
}

.section-main-button {
    display: inline-block;
    text-decoration: none;
    background-color: #8fbc8f;
    border: none;
    border-radius: 25px;
    color: #fff;
    font-weight: 700;
    text-transform: uppercase;
    padding: 12px 30px;
    cursor: pointer;
    transition: background-color 0.2s ease, transform 0.2s ease;
}

.section-main-button:hover {
    background-color: #7aa87a;
    transform: translateY(-1px);
}

.second-section {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 40px;
    padding: 90px 24px;
}

.second-section-img {
    width: 100%;
    max-width: 500px;
    height: auto;
    border: 5px solid #556b2f;
    border-radius: 20px;
    object-fit: cover;
}

.second-section-info {
    max-width: 600px;
}

.section-subtitle {
    margin-top: 0;
    margin-bottom: 10px;
    color: #8fbc8f;
    font-size: 18px;
    font-weight: 700;
    text-transform: uppercase;
}

.section-title {
    margin-top: 0;
    margin-bottom: 32px;
    color: #556b2f;
    font-size: 32px;
    font-weight: 700;
    line-height: 1.25;
}

.second-section-text {
    margin: 0 0 24px;
    color: #666;
    font-size: 18px;
}

.second-section-name {
    margin: 0;
    color: #556b2f;
}

.second-section-name2 {
    color: #8fbc8f;
    font-weight: 700;
    text-transform: uppercase;
}

.third-section {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    background-color: #f5f5f5;
    padding: 90px 20px;
}

.third-section-books {
    display: flex;
    justify-content: center;
    align-items: flex-start;
    margin-top: 32px;
    flex-wrap: wrap;
    gap: 24px 20px;
    max-width: 1200px;
    width: 100%;
}

.third-section-book {
    display: flex;
    flex-direction: column;
    align-items: center;
    width: 240px;
    padding: 12px;
    border-radius: 12px;
    transition: transform 0.2s ease, background-color 0.2s ease;
}

.third-section-book:hover {
    background-color: #fff;
    transform: translateY(-3px);
}

.book-img {
    height: 200px;
    width: auto;
    object-fit: contain;
    border-radius: 6px;
}

.book-title {
    margin-top: 12px;
    margin-bottom: 6px;
    color: #556b2f;
    font-size: 20px;
    font-weight: 700;
    line-height: 1.3;
}

.book-author {
    margin: 2px 0 6px;
    color: #666;
    font-size: 15px;
}

.book-price {
    margin: 0;
    color: #8fbc8f;
    font-size: 20px;
    font-weight: 700;
}

.footer {
    display: flex;
    flex-direction: column;
    align-items: center;
    background-color: #2f4f4f;
    padding: 90px 20px;
}

.footer-title {
    color: #fff;
    text-align: center;
}

.footer-text {
    width: 100%;
    max-width: 600px;
    text-align: center;
    margin-top: 0;
    margin-bottom: 24px;
    color: #8fbc8f;
    font-size: 18px;
}

.footer-text-main {
    color: #fff;
}

.footer-form {
    display: flex;
    flex-direction: column;
    align-items: center;
    width: 100%;
    max-width: 400px;
}

.form-title {
    margin-top: 16px;
    margin-bottom: 8px;
    text-align: center;
    color: #fff;
    font-size: 14px;
    font-weight: 700;
    text-transform: uppercase;
}

.form-input {
    width: 100%;
    height: 42px;
    margin-bottom: 8px;
    padding: 0 12px;
    background-color: #2f4f4f;
    color: #fff;
    font-family: inherit;
    font-size: 16px;
    border: 1px solid #fff;
    border-radius: 8px;
}

.form-input:focus {
    outline: 2px solid #8fbc8f;
    border-color: #8fbc8f;
}

.footer-button {
    margin-top: 28px;
    padding: 12px 28px;
    background-color: #8fbc8f;
    color: #fff;
    font-family: inherit;
    font-size: 15px;
    font-weight: 700;
    text-transform: uppercase;
    border: none;
    border-radius: 25px;
    cursor: pointer;
    transition: background-color 0.2s ease, transform 0.2s ease;
}

.footer-button:hover {
    background-color: #7aa87a;
    transform: translateY(-1px);
}

/* Планшети та менші екрани */
@media (max-width: 900px) {
    .second-section {
        flex-direction: column;
        text-align: center;
        padding: 70px 20px;
        gap: 30px;
    }

    .second-section-info {
        max-width: 100%;
    }
}

/* Смартфони */
@media (max-width: 600px) {
    .section-main {
        padding: 36px 16px;
    }

    .section-main-logo {
        width: 120px;
    }

    .section-main-title {
        font-size: 36px;
        margin-top: 24px;
    }

    .section-main-subtitle {
        font-size: 18px;
        margin-bottom: 28px;
    }

    .second-section,
    .third-section,
    .footer {
        padding: 60px 16px;
    }

    .section-title {
        font-size: 26px;
        margin-bottom: 24px;
    }

    .second-section-text {
        font-size: 16px;
    }

    .third-section-book {
        width: 100%;
        max-width: 280px;
    }

    .footer-text {
        font-size: 16px;
    }
}

