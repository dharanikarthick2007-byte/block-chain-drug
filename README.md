const API_BASE = 'http://localhost:3000/api';

// Tab management
function openTab(tabName) {
    // Hide all tab contents
    const tabContents = document.getElementsByClassName('tab-content');
    for (let i = 0; i < tabContents.length; i++) {
        tabContents[i].classList.remove('active');
    }

    // Remove active class from all tab buttons
    const tabButtons = document.getElementsByClassName('tab-button');
    for (let i = 0; i < tabButtons.length; i++) {
        tabButtons[i].classList.remove('active');
    }

    // Show the specific tab content
    document.getElementById(tabName).classList.add('active');
    
    // Add active class to the button that opened the tab
    event.currentTarget.classList.add('active');
}

// Medicine verification
async function verifyMedicine() {
    const serialNumber = document.getElementById('serialNumber').value.trim();
    const resultDiv = document.getElementById('verificationResult');
    
    if (!serialNumber) {
        alert('Please enter a serial number');
        return;
    }

    try {
        const response = await fetch(`${API_BASE}/verify/${serialNumber}`);
        const data = await response.json();
        
        if (data.success) {
            displayVerificationResult(data);
        } else {
            resultDiv.innerHTML = `
                <div class="medicine-info invalid">
                    <h3>❌ Medicine Not Found</h3>
                    <p>The serial number "${serialNumber}" was not found in our system.</p>
                </div>
            `;
            resultDiv.style.display = 'block';
        }
    } catch (error) {
        alert('Error verifying medicine: ' + error.message);
    }
}

function displayVerificationResult(data) {
    const resultDiv = document.getElementById('verificationResult');
    const medicine = data.medicine;
    const isValid = data.isValid;
    
    const statusMap = {
        0: 'Manufactured',
        1: 'Shipped', 
        2: 'Received',
        3: 'Dispensed',
        4: 'Consumed',
        5: 'Recalled'
    };
    
    const statusClass = isValid ? 'valid' : 'invalid';
    const statusText = isValid ? 'VALID' : 'INVALID';
    const statusIcon = isValid ? '✅' : '❌';
    
    let resultHTML = `
        <div class="medicine-info ${statusClass}">
            <h3>${statusIcon} Medicine Verification Result</h3>
            <div class="info-row">
                <span class="info-label">Drug Name:</span>
                <span class="info-value">${medicine.drugName}</span>
            </div>
            <div class="info-row">
                <span class="info-label">Serial Number:</span>
                <span class="info-value">${# block-chain-drug
