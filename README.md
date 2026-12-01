# NETWORKWALKS-TEMITOPE-B084-WK3-PASSWORD-CRACKING-WITH-JTR-NW-TOOLS
## 🧩 Password cracking of .pdf files using John the Ripper (JTR) and NetworkWalks tools
### 🚀 Project Overview:
<p>This project documents a hands-on exercise in recovering passwords from password-protected PDF documents in an authorized laboratory environment.</p>
<p>Using various cybersecurity tools, the exercise examined PDF password protection, extracted and analyzed hashes, and recovered passwords.</p>
<p>The main objective was to gain practical password-security experience and learn how password-recovery techniques can exploit weak passwords.</p>

### 🎯 Objectives:
*	PDF password protection.<br>
*	PDF password hash extraction.<br>
*	PDF password hash cracking.<br>
*	PDF password recovery.<br>
*	PDF password verification.<br>
*	Explore John the Ripper password recovery tools.<br>
*	Explore online hash-cracking platforms.<br>
*	Explore Networkwalks password recovery tools.<br>
### 🛠️ Tools Used:
<table>
      <tr>
        <th>Tools</th>
        <th>Usage</th>
      </tr>
      <tr>
        <td>John the Ripper GUI (JTR GUI)</td>
        <td>Password recovery and hash analysis</td>
      </tr>
      <tr>
        <td>OnlineHashCrack</td>
        <td>Online hash analysis and recovery</td>
      </tr>
        <tr>
        <td>NetworkWalks Hash-Calculator</td>
        <td>Hash calculation</td>
      </tr>
        <tr>
        <td>NetworkWalks Password</td>
        <td>Cracker	Password recovery</td>
      </tr>
  </table>
  
### Test Documents:
The following documents were used for the test:
*	My Locked PDF1.pdf
*	My Locked PDF2.pdf
*	My Locked PDF3.pdf
  
### Methodology
### 1. PDF Validation
Validating PDF documents.
### 2. Hash Extraction
    1. Open an OnlineHashCrack website & upload the PDF file to find its hash.
    2. Copy the hash generated and save it in Notepad.
### 3. Hash Calculation and Analysis
<p>We employed two different tools for the calculation anad analysis</p>
<ol type="1">
    <li> Using John the Ripper GUI tool to extract the clear password from the hash.</li>
    <li>Using NetworkWalks Tools</li>
</ol> 

### Hash Calculation and Extraction with NetworkWalks Tools.  
    1. Uploaded a locked password on NetworkWalks Hash Calculator to generate MD5, SHA-1, SHA-256, SHA-384, SHA-512, or extract a crackable hash from a password-protected PDF.
    2. Extract the $PDF$ Hash and paste on NetworkWalks Password Cracker to expose the password from Hash.
### 4. Verify Password   
    After the extracting, the extracted password was used to verify access to the protected PDF document. 
    Verification was successful and the locked pdf was opened.
    
### 📸 Screenshot Evidence Collected
Screenshots from the exercise are below.<br>
<b>Locked PDF file</b><br>
<img width="541" height="366" alt="Locked PDF file" src="https://github.com/user-attachments/assets/c67d53b5-1407-41c3-b581-fd66004bafed" /><br>
<b>Hash Extraction with an Online Hash Tool</b><br>
<img width="794" height="554" alt="Password Hash with JTR P2" src="https://github.com/user-attachments/assets/54701a87-0dbd-412e-a4e3-8bc6caab46e9" /><br>
<b>Hash Calculation and Extraction with JTR tool</b><br>
<img width="867" height="686" alt="Password Hash with JTR P3" src="https://github.com/user-attachments/assets/e53b4544-0cfe-4a2a-b1a1-269098f36599" /><br>
<b>Hash Calculation and Extraction with NetworkWalks Tools.</b><br>
<b>1. NetworkWalks Hash Calculator.</b><br>
<img width="605" height="542" alt="Password Hash with NW 1" src="https://github.com/user-attachments/assets/30e83459-e4c6-4483-bf49-06aeebe78e55" /><br>
<b>2. NetworkWalks Password Cracker</b><br>
<img width="459" height="567" alt="Password Hash with NW P 2" src="https://github.com/user-attachments/assets/ad273404-14af-4a5c-bb2e-cc3c5466b54e" /><br>
<b>Password Verification Success</b><br>
My Locked PDF1.pdf<br>
<img width="417" height="565" alt="Password Hash with JTR P5" src="https://github.com/user-attachments/assets/43e39506-3d69-4a76-89a5-c2f802f759a2" /><br>
My Locked PDF2.pdf<br>
<img width="409" height="577" alt="Password Hash with NW P 3" src="https://github.com/user-attachments/assets/d97a8481-5179-482f-a898-bfcbdd6397e3" /><br>
My Locked PDF3.pdf<br>
<img width="546" height="587" alt="Password Hash with NW PA 3" src="https://github.com/user-attachments/assets/586e8aa3-7f38-4df7-ae5d-b2282325c0db" /><br>

### 💡 Knowledge Gained
* Understanding PDF password protection.
* Learning hash extraction and analysis.
* Using online hash-extraction services.
* Using John the Ripper tool.
* Extracted PDF Hash must start with a dollar ($) sign like '$HashPDF' 
* Using NetworkWalks Hash Calculator and Password Cracker Recovery tools.
* Learning hoe to create a personal word list file

### 📝 Recommendations
1.	Avoid known words that can make a dictionary attack easy
2.	Use long, alphanumeric characters with special characters for password
3.	Use a password manager like Google's to securely safe passwords.

### 📡 Conclusion
Password cracking is the process of recovering passwords from stored data or protected files, primarily used by security professionals to evaluate password strength and illustrate risks associated with weak passwords. 
A password is stored as a hash, an altered representation, which is extracted and tested using a cracking tool until a match is found. 
Password hashing, cracking, and recovery are essential tools for cybersecurity experts.


  

  
