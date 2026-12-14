## Weekly Schedule

<style>
.schedule { width: 100%; border-collapse: collapse; table-layout: fixed; text-align: center; font-size: 0.9em; }
.schedule th, .schedule td { border: 1px solid rgba(127,127,127,0.3); padding: 6px 4px; overflow-wrap: anywhere; hyphens: auto; box-sizing: border-box; }
.schedule thead tr { background: rgba(127,127,127,0.12); }
.schedule th:first-child, .schedule td:first-child { width: 16%; }

@media (max-width: 720px) {
  .schedule thead { display: none; }
  .schedule, .schedule tbody, .schedule tr, .schedule td { display: block; width: auto; }
  .schedule tr { border: 1px solid rgba(127,127,127,0.3); border-radius: 6px; margin-bottom: 8px; overflow: hidden; text-align: left; }
  .schedule td { border: none; padding: 4px 10px; }
  .schedule td:first-child { width: auto; background: rgba(127,127,127,0.12); font-weight: bold; }
  .schedule td:empty { display: none; }
  .schedule td:not(:first-child)::before { content: attr(data-label) ": "; font-weight: bold; }
  .schedule tr:not(:has(td:not(:first-child):not(:empty))) { display: none; }
}
</style>

<table class="schedule">
  <thead>
    <tr><th>Time</th><th>Monday</th><th>Tuesday</th><th>Wednesday</th><th>Thursday</th><th>Friday</th></tr>
  </thead>
  <tbody>
    <tr><td>08:45 - 09:30</td><td data-label="Monday"></td><td data-label="Tuesday"></td><td data-label="Wednesday"></td><td data-label="Thursday"></td><td data-label="Friday"></td></tr>
    <tr><td>09:45 - 10:30</td><td data-label="Monday"></td><td data-label="Tuesday"></td><td data-label="Wednesday"></td><td data-label="Thursday">Senior Design Project Meeting</td><td data-label="Friday">CENG567</td></tr>
    <tr><td>10:45 - 11:30</td><td data-label="Monday"></td><td data-label="Tuesday">Office Hour</td><td data-label="Wednesday"></td><td data-label="Thursday">Senior Design Project Meeting</td><td data-label="Friday">CENG567</td></tr>
    <tr><td>11:45 - 12:30</td><td data-label="Monday"></td><td data-label="Tuesday"></td><td data-label="Wednesday"></td><td data-label="Thursday"></td><td data-label="Friday">CENG567</td></tr>
    <tr><td>13:30 - 14:15</td><td data-label="Monday">CENG211</td><td data-label="Tuesday"></td><td data-label="Wednesday"></td><td data-label="Thursday">Berkay Arda (MSc)</td><td data-label="Friday"></td></tr>
    <tr><td>14:30 - 15:15</td><td data-label="Monday">CENG211</td><td data-label="Tuesday"></td><td data-label="Wednesday"></td><td data-label="Thursday">Tural Haciyev (MSc)</td><td data-label="Friday"></td></tr>
    <tr><td>15:30 - 16:15</td><td data-label="Monday">CENG211</td><td data-label="Tuesday"></td><td data-label="Wednesday"></td><td data-label="Thursday"></td><td data-label="Friday"></td></tr>
    <tr><td>16:30 - 17:15</td><td data-label="Monday"></td><td data-label="Tuesday"></td><td data-label="Wednesday"></td><td data-label="Thursday"></td><td data-label="Friday"></td></tr>
    <tr><td>17:30 - 18:15</td><td data-label="Monday"></td><td data-label="Tuesday"></td><td data-label="Wednesday"></td><td data-label="Thursday"></td><td data-label="Friday"></td></tr>
    <tr><td>18:30 - 19:15</td><td data-label="Monday"></td><td data-label="Tuesday"></td><td data-label="Wednesday"></td><td data-label="Thursday"></td><td data-label="Friday"></td></tr>
  </tbody>
</table>
