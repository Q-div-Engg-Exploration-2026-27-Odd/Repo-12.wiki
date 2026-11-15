<h1>
    Automated Food Washing Machine<br>
    (Using Salt Water)
</h1>

<div class="flowchart">

    <div class="node start">START</div>
    <div class="arrow">↓</div>

    <div class="node">Initialize System</div>
    <div class="arrow">↓</div>

    <div class="node">Check Lid Sensor</div>
    <div class="arrow">↓</div>

    <div class="node decision">Is Lid Closed?</div>

    <p class="no">NO → Check Lid Sensor Again</p>
    <div class="arrow">↓</div>
    <p class="yes">YES</p>

    <div class="node">Press Start Button</div>
    <div class="arrow">↓</div>

    <div class="node process">
        Start DC Motor<br>(Rotate Basket)
    </div>
    <div class="arrow">↓</div>

    <div class="node process">Start Water Pump</div>
    <div class="arrow">↓</div>

    <div class="node process">
        Spray Salt Water<br>Through Nozzles
    </div>
    <div class="arrow">↓</div>

    <div class="node process">Continue Washing</div>
    <div class="arrow">↓</div>

    <div class="node decision">
        Washing Time Completed?
    </div>

    <p class="no">NO → Continue Washing</p>
    <div class="arrow">↓</div>
    <p class="yes">YES</p>

    <div class="node process">Stop Water Pump</div>
    <div class="arrow">↓</div>

    <div class="node process">Stop DC Motor</div>
    <div class="arrow">↓</div>

    <div class="node end">WASHING COMPLETED</div>

    <div class="emergency-section">
        <h3 style="color:#a52a2a; margin:25px;">
            Emergency Stop Mechanism
        </h3>

        <div class="node emergency">Emergency Stop</div>
        <div class="arrow">↓</div>

        <div class="node process">
            Stop Motor<br>and Water Pump
        </div>
        <div class="arrow">↓</div>

        <div class="node end">SYSTEM STOPPED</div>
    </div>

</div>

<footer>
    Automated Food Washing Machine Project
</footer>