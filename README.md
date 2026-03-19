🎭 Playwright Test Automation Project
📌 Overview

This project that I did in my SSI Master demonstrates end-to-end test automation of an e-commerce web application using Playwright.
It covers essential user workflows such as registration, login, product browsing, cart management, and checkout.

The goal of this project is to showcase how modern automation tools can be used to validate real user behavior efficiently and reliably.

🚀 Technologies Used

Playwright (Test Automation Framework)

Node.js (Runtime Environment)

JavaScript (Test Implementation)

Demo Web Shop (Test Application)

🧪 Test Scenarios Covered
👤 Registration Tests

Successful user registration with valid data

Validation of required fields

Password confirmation mismatch

🔐 Login Tests

Login after registration

Login with invalid credentials

Login with empty fields

Logout functionality

🛒 Catalog & Shopping Tests

Navigate to product categories

Verify product listing

Sort products by price

Add/remove items from cart

Validate empty cart behavior

🔎 Search & Wishlist

Search for existing products

Search for non-existing products

Add product to wishlist

💳 Checkout Flow

Proceed to checkout

Complete full order process

Verify successful order confirmation

🛠️ Installation & Setup
# Clone the repository
git clone <your-repo-link>
cd playwright-project

# Install dependencies
npm install

# Install Playwright browsers
npx playwright install
▶️ Running Tests
# Run all tests
npx playwright test

# Run in headed mode (with browser UI)
npx playwright test --headed

# Run with Playwright UI mode
npx playwright test --ui

# Show HTML report
npx playwright show-report
⚡ Key Features

✅ End-to-end test automation

✅ Clean and structured test files

✅ Use of Playwright locators and assertions

✅ Dynamic test data (unique email generation)

✅ Coverage of both positive and negative scenarios

✅ Realistic e-commerce user flows

🧠 Additional Tools Used
🎯 Playwright UI Mode

Visual debugging of tests

Step-by-step execution

🤖 Codegen

Generates test scripts automatically

Helps speed up development

Requires manual refinement for best quality

📁 Project Structure

tests/
│-- register.spec.js
│-- login.spec.js
│-- catalog.spec.js

📸 Screenshots

<img width="1083" height="813" alt="Screenshot 2026-03-13 161927" src="https://github.com/user-attachments/assets/2512dd8d-bf3f-4b81-8f7c-c036b4f88a8f" />
<img width="1068" height="579" alt="Screenshot 2026-03-13 161753" src="https://github.com/user-attachments/assets/a669554f-7c27-421c-8292-842f05bbc77f" />
<img width="1360" height="592" alt="Screenshot 2026-03-13 161502" src="https://github.com/user-attachments/assets/88c20d76-b8e0-4262-8818-06f61e559225" />
<img width="1429" height="712" alt="Screenshot 2026-03-13 161414" src="https://github.com/user-attachments/assets/1c179068-7a96-4c7b-a515-920b937f2075" />
<img width="269" height="80" alt="Screenshot 2026-03-13 161058" src="https://github.com/user-attachments/assets/f1aae3e1-2468-4b4a-ac92-1b909ca010e8" />
<img width="1009" height="606" alt="Screenshot 2026-03-13 161049" src="https://github.com/user-attachments/assets/9f98e8e6-0977-4844-8d4d-2a474896b5de" />
<img width="1195" height="57" alt="Screenshot 2026-03-13 160405" src="https://github.com/user-attachments/assets/849d997d-d4ad-422a-a407-b8497c1be94b" />
<img width="1569" height="936" alt="Screenshot 2026-03-13 155312" src="https://github.com/user-attachments/assets/fd3fb9c1-7a84-4b22-98a6-74e8ff7f1cde" />
<img width="1049" height="321" alt="Screenshot 2026-03-13 155300" src="https://github.com/user-attachments/assets/38aff6ef-46e5-408e-b979-11984ab527ce" />
<img width="1562" height="933" alt="Screenshot 2026-03-13 155058" src="https://github.com/user-attachments/assets/b4e64db8-f44d-418d-a047-408c021edfdc" />
<img width="286" height="215" alt="Screenshot 2026-03-13 155023" src="https://github.com/user-attachments/assets/9f06c5ab-3b5f-4380-be04-8341494481b6" />
<img width="1060" height="948" alt="Screenshot 2026-03-13 152521" src="https://github.com/user-attachments/assets/b12bc6ad-6268-47d6-90a6-1c67e7e638d1" />
<img width="369" height="252" alt="Screenshot 2026-03-13 152355" src="https://github.com/user-attachments/assets/e1f152ff-dbab-4263-a17c-31664888fc30" />
<img width="1045" height="636" alt="Screenshot 2026-03-13 152335" src="https://github.com/user-attachments/assets/1db1baf0-7d9a-4203-a16f-3c4ddf2071ca" />
<img width="802" height="367" alt="Screenshot 2026-03-13 145949" src="https://github.com/user-attachments/assets/1dccbf29-0f34-4973-ba6c-caef1fdb5849" />
<img width="1218" height="778" alt="Screenshot 2026-03-13 124546" src="https://github.com/user-attachments/assets/93b6c929-94ca-47b9-bb82-17d32200f563" />
<img width="1407" height="684" alt="Screenshot 2026-03-13 124535" src="https://github.com/user-attachments/assets/187428c0-d896-4ef1-9ac0-bab8b16de826" />
<img width="1582" height="980" alt="playwright_UI" src="https://github.com/user-attachments/assets/a7102a53-fbd5-4728-acde-48a561356cd4" />
<img width="944" height="235" alt="playwright_latest" src="https://github.com/user-attachments/assets/c9622de3-3c6f-461e-a9b1-22ca57586367" />
<img width="660" height="815" alt="nodejs_download" src="https://github.com/user-attachments/assets/39b965a5-64b0-4c6f-83ca-5c44292fe9f2" />
<img width="1880" height="914" alt="codegen2" src="https://github.com/user-attachments/assets/2c092a9f-636c-4fb6-aaca-36f9482d99a4" />
<img width="1867" height="946" alt="codegen1" src="https://github.com/user-attachments/assets/4fdbe7f6-bd02-4ba6-a2e3-aed18297a8c5" />
<img width="1261" height="665" alt="succesful_register_result" src="https://github.com/user-attachments/assets/aad39444-6f0f-4b6b-ae31-bcfe9a84bae0" />
<img width="1189" height="893" alt="succesful_register_code" src="https://github.com/user-attachments/assets/e42fdc35-8a45-4b38-8918-9458b5d209e5" />
<img width="1260" height="551" alt="Screenshot 2026-03-13 162734" src="https://github.com/user-attachments/assets/a5237467-fe27-4989-a731-edb04bbb7579" />
<img width="1257" height="534" alt="Screenshot 2026-03-13 162413" src="https://github.com/user-attachments/assets/ee46a0cf-9d47-4c96-8326-38a79c484640" />
<img width="1211" height="501" alt="Screenshot 2026-03-13 162358" src="https://github.com/user-attachments/assets/b227fc31-4ff8-4147-a717-0e8bd78f5c49" />
<img width="1555" height="564" alt="Screenshot 2026-03-13 162303" src="https://github.com/user-attachments/assets/138ad812-968b-493c-8170-8f872199bf4e" />
<img width="1237" height="515" alt="Screenshot 2026-03-17 055437" src="https://github.com/user-attachments/assets/7513e019-a3f1-4c23-b502-8c17e17b1f5b" />
<img width="655" height="218" alt="Screenshot 2026-03-17 054810" src="https://github.com/user-attachments/assets/93441c1e-e8da-4731-a4f3-800813fadc1d" />
<img width="1122" height="492" alt="Screenshot 2026-03-17 054331" src="https://github.com/user-attachments/assets/a16e1dc3-a4cb-42ad-ab40-15f50b42d4b0" />
<img width="796" height="402" alt="Screenshot 2026-03-17 054315" src="https://github.com/user-attachments/assets/0fdca90e-e7ce-44ab-81bd-49aeafafedf4" />
<img width="838" height="486" alt="Screenshot 2026-03-17 054117" src="https://github.com/user-attachments/assets/601260ca-62a2-4b3b-86d5-06b56f997cb5" />
<img width="828" height="494" alt="Screenshot 2026-03-17 051052" src="https://github.com/user-attachments/assets/b6f49df9-9552-40fa-9c6c-f64d268e5eed" />
<img width="796" height="501" alt="Screenshot 2026-03-17 050835" src="https://github.com/user-attachments/assets/f682670c-ea67-4be1-9a77-bb1c792cc344" />
<img width="778" height="470" alt="Screenshot 2026-03-17 045642" src="https://github.com/user-attachments/assets/eb0faef9-35d3-4913-9428-30a37f119be1" />
<img width="1189" height="498" alt="Screenshot 2026-03-17 014805" src="https://github.com/user-attachments/assets/31c7dc84-bf17-44c1-8e0c-5f3943eb648c" />
<img width="1110" height="510" alt="Screenshot 2026-03-17 014631" src="https://github.com/user-attachments/assets/00043da2-d1c4-4b70-bbb7-60f97479518c" />
<img width="795" height="516" alt="Screenshot 2026-03-17 014526" src="https://github.com/user-attachments/assets/8b98459d-9790-4dd0-af9e-6df83b132d4d" />
<img width="788" height="309" alt="Screenshot 2026-03-17 014121" src="https://github.com/user-attachments/assets/0b590122-59e8-45d6-9dbd-1b2838204e5f" />
<img width="768" height="419" alt="Screenshot 2026-03-17 013752" src="https://github.com/user-attachments/assets/b952652f-0530-4024-9cac-26ffbb36efb8" />
<img width="638" height="433" alt="Screenshot 2026-03-17 011347" src="https://github.com/user-attachments/assets/769e6be2-f54f-4c38-8733-3538728f8b87" />
<img width="1123" height="564" alt="reg_succ" src="https://github.com/user-attachments/assets/181c167d-4fa0-420a-b03f-52db258bdca0" />
<img width="1162" height="482" alt="password_conf_ui" src="https://github.com/user-attachments/assets/2575727e-b58d-47c0-9f44-698ca8817958" />
<img width="977" height="583" alt="password_conf_code" src="https://github.com/user-attachments/assets/e878d9a9-1721-41c8-ac1a-9414ccbed795" />
<img width="1210" height="535" alt="nav_books_ui" src="https://github.com/user-attachments/assets/4f6289a3-88d8-452b-98ee-3480a14102bc" />
<img width="822" height="433" alt="nav_books_code" src="https://github.com/user-attachments/assets/93e4a9bb-6c4f-4cac-8816-1774ebf666b4" />
<img width="1157" height="472" alt="logout_ui" src="https://github.com/user-attachments/assets/bf07c9b9-10e9-4686-a463-266d19ddb4ef" />
<img width="759" height="605" alt="logout_code" src="https://github.com/user-attachments/assets/e2860cc3-e07a-493f-b94c-7efe95e8e71d" />
<img width="797" height="474" alt="login_invalid_cred_ui" src="https://github.com/user-attachments/assets/aef02f67-da3d-4905-833e-dfc229cfa002" />
<img width="697" height="348" alt="login_invalid_cred_code" src="https://github.com/user-attachments/assets/3930d432-9e0b-40bd-9a50-54b3760fd2bf" />
<img width="496" height="404" alt="login_emply_field_ui" src="https://github.com/user-attachments/assets/9f30aaab-0f6a-431c-b86c-da0069106702" />
<img width="667" height="311" alt="login_emply_field_code" src="https://github.com/user-attachments/assets/dc774c16-3f34-4a33-8a26-e88b871e366b" />
<img width="1183" height="480" alt="login_after_reg_ui" src="https://github.com/user-attachments/assets/c2979a90-46fa-4a00-a52d-daa691ca1e82" />
<img width="886" height="789" alt="login_after_reg_code" src="https://github.com/user-attachments/assets/f05ea75f-bec4-4aa0-983a-4f834b0e2d1a" />
<img width="658" height="359" alt="field_required_code ui" src="https://github.com/user-attachments/assets/0c9e86b0-0580-4632-a584-c2fab5bc0cf2" />
<img width="1058" height="397" alt="field_required_code" src="https://github.com/user-attachments/assets/eb1f2fa4-01bc-425e-a0ae-c08ffac064c7" />
<img width="884" height="392" alt="complete_checkout_ui6" src="https://github.com/user-attachments/assets/a6ee0228-5b82-4c84-8668-da78a10c9a9b" />
<img width="311" height="212" alt="complete_checkout_ui5" src="https://github.com/user-attachments/assets/12e5f3b1-6f8a-4aa4-9024-2315051c97f7" />
<img width="401" height="273" alt="complete_checkout_ui4" src="https://github.com/user-attachments/assets/4111cf41-ab37-4d8a-a321-55f1027702ad" />
<img width="528" height="278" alt="complete_checkout_ui3" src="https://github.com/user-attachments/assets/1981ed57-69f0-4001-8b00-e589401c0f72" />
<img width="1103" height="618" alt="complete_checkout_ui2" src="https://github.com/user-attachments/assets/25c22132-af32-4739-9201-f3d47605ead3" />
<img width="1248" height="552" alt="complete_checkout_ui1" src="https://github.com/user-attachments/assets/0e1956c6-71ea-4d92-997b-c540d1c23040" />
<img width="914" height="726" alt="complete_checkout_code1" src="https://github.com/user-attachments/assets/9af5f7f8-37c9-41ba-9513-f032e3af1f18" />
<img width="1209" height="496" alt="add_book_shop_ui" src="https://github.com/user-attachments/assets/6f535281-3039-4019-b36c-621f0f67ae92" />
<img width="818" height="298" alt="add_book_shop_code" src="https://github.com/user-attachments/assets/ea0833e6-8854-4baf-9c58-15bbc4f1dfe0" />
<img width="1225" height="499" alt="wishlist_ui" src="https://github.com/user-attachments/assets/598a27a8-7152-4fab-9545-00f164ed979f" />
<img width="789" height="293" alt="wishlist_code" src="https://github.com/user-attachments/assets/5285d1ac-8be9-4b8c-9364-95883782ca01" />
<img width="1156" height="530" alt="verif_count_ui" src="https://github.com/user-attachments/assets/5e1ff153-bd06-4e21-815a-c11a0a7c75da" />
<img width="635" height="221" alt="verif_count_code" src="https://github.com/user-attachments/assets/a14b08d5-d0e4-4c67-a56d-680f49ef8b27" />
<img width="1235" height="529" alt="user_checkout_ui" src="https://github.com/user-attachments/assets/cf8aa527-85fa-4911-bab5-f287890a3212" />
<img width="945" height="802" alt="user_checkout_code" src="https://github.com/user-attachments/assets/2e85ebb2-5c39-41f4-ba08-0b27786ffa3f" />
<img width="682" height="306" alt="sort_price_code" src="https://github.com/user-attachments/assets/31169fa3-be1d-487a-a739-8bdcc21dc4f3" />
<img width="1155" height="511" alt="sort_book_price_ui" src="https://github.com/user-attachments/assets/744c1df4-6f6b-4b44-99d3-5925e1cfd962" />
<img width="1218" height="647" alt="search_ui" src="https://github.com/user-attachments/assets/52aba29c-0926-43ca-b705-a517397e3a6b" />
<img width="688" height="426" alt="search_code" src="https://github.com/user-attachments/assets/4b2458ef-8cf9-4ea8-8658-7518b08919b9" />
<img width="1212" height="550" alt="Screenshot 2026-03-17 055642" src="https://github.com/user-attachments/assets/cf7afd5c-cc5f-4677-83e6-de6ce59e3760" />
<img width="1164" height="503" alt="Screenshot 2026-03-17 055630" src="https://github.com/user-attachments/assets/cc431a13-62f4-48e0-836d-bc7cf6414296" />
<img width="1030" height="695" alt="Screenshot 2026-03-17 055611" src="https://github.com/user-attachments/assets/27882c40-c8dc-4dc1-a205-c7e2cd32e4e1" />


🎯 Conclusion

This project highlights how Playwright can be used to build reliable and scalable automation for modern web applications.
It demonstrates best practices in structuring tests, handling dynamic data, and validating complete user journeys.
