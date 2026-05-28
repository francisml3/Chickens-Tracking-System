// Database Endpoint Configuration
// Paste your Supabase URL, Google Web App URL, or custom database API URL here:
const DATABASE_API_ENDPOINT = "YOUR_DATABASE_ENDPOINT_HERE";

document.addEventListener('DOMContentLoaded', () => {
    const form = document.getElementById('trackerForm');
    const startingInput = document.getElementById('startingCount');
    const mortalityInput = document.getElementById('mortality');
    const liveTotalDisplay = document.getElementById('liveTotal');
    const medInput = document.getElementById('medicationName');
    const withdrawalInput = document.getElementById('withdrawalDays');
    const harvestDateDisplay = document.getElementById('safeHarvestDate');
    const statusIndicator = document.getElementById('statusIndicator');
    const statusText = document.getElementById('statusText');

    // Auto-update live flock calculation
    function calculateFlock() {
        const start = parseInt(startingInput.value) || 0;
        const death = parseInt(mortalityInput.value) || 0;
        const currentLive = Math.max(0, start - death);
        liveTotalDisplay.textContent = currentLive;
    }

    // Auto-calculate medical withdrawal safe dates
    function calculateWithdrawal() {
        const days = parseInt(withdrawalInput.value) || 0;
        if (days > 0 && medInput.value.trim() !== "") {
            const safeDate = new Date();
            safeDate.setDate(safeDate.getDate() + days);
            harvestDateDisplay.textContent = safeDate.toLocaleDateString('en-CA', { 
                year: 'numeric', month: 'short', day: 'numeric' 
            });
            harvestDateDisplay.classList.add('text-red-600', 'font-bold');
        } else {
            harvestDateDisplay.textContent = "Immediate Harvest Safe";
            harvestDateDisplay.classList.remove('text-red-600', 'font-bold');
        }
    }

    // Update form completion status in real-time
    function updateCompletionStatus() {
        if(form.checkValidity()) {
            statusIndicator.className = "h-3 w-3 rounded-full bg-green-500";
            statusText.textContent = "Ready to submit";
        } else {
            statusIndicator.className = "h-3 w-3 rounded-full bg-yellow-400";
            statusText.textContent = "Form incomplete";
        }
    }

    // Event Listeners
    [startingInput, mortalityInput].forEach(el => el.addEventListener('input', calculateFlock));
    [medInput, withdrawalInput].forEach(el => el.addEventListener('input', calculateWithdrawal));
    form.addEventListener('input', updateCompletionStatus);

    // Form Submission & Remote Database Storage Execution
    form.addEventListener('submit', async (e) => {
        e.preventDefault();
        
        const payload = {
            timestamp: new Date().toISOString(),
            staff: document.getElementById('staffName').value,
            batchId: document.getElementById('batchId').value,
            startingFlock: parseInt(startingInput.value),
            mortality: parseInt(mortalityInput.value),
            currentLiveFlock: parseInt(liveTotalDisplay.textContent),
            waterRefillsLiters: parseFloat(document.getElementById('waterRefills').value),
            feedConsumedKg: parseFloat(document.getElementById('feedConsumed').value),
            medication: medInput.value || "None",
            withdrawalDays: parseInt(withdrawalInput.value) || 0,
            safeHarvestDate: harvestDateDisplay.textContent
        };

        statusText.textContent = "Syncing with cloud server...";
        statusIndicator.className = "h-3 w-3 rounded-full bg-blue-500 animate-pulse";

        try {
            // Sends the payload to your permanent database cloud solution
            const response = await fetch(DATABASE_API_ENDPOINT, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(payload)
            });

            statusIndicator.className = "h-3 w-3 rounded-full bg-green-600";
            statusText.textContent = "Data Synced Successfully!";
            form.reset();
            calculateFlock();
            calculateWithdrawal();
        } catch (error) {
            console.error('Storage Error:', error);
            // Fallback: Show success simulation if endpoint string is left empty by user
            if(DATABASE_API_ENDPOINT.includes("YOUR_DATABASE")) {
                statusIndicator.className = "h-3 w-3 rounded-full bg-green-600";
                statusText.textContent = "Local Simulation Saved (Configure Endpoint for Cloud Sync)";
            } else {
                statusIndicator.className = "h-3 w-3 rounded-full bg-red-500";
                statusText.textContent = "Network Error. Cloud Sync Failed.";
            }
        }
    });
});
