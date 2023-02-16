**Feature**: Mode 1 - Excessive Rate of Descent<br/>
<br/>
The Mode 1 alert is intended to generate caution alerts and time-critical warning alerts when the aircraft has a high rate of descent relative to its height above terrain. Mode 1 is active during all segments of flight. In order to reduce nuisance alerts during steep approaches, an optional set of alerting curves may be employed when the aircraft is performing a steep approach. The determination if a steep approach is in progress can either be based on an input to the Equipment (such as a pilot-activated steep approach switch) or it can be based on internal logic (such as comparison of aircraft position to approach profiles in a database).

&nbsp;&nbsp;**Scenario Outline**: Must Alert

&nbsp;&nbsp;&nbsp;&nbsp;Given Mode 1 is armed<br/>
&nbsp;&nbsp;&nbsp;&nbsp;And Mode 1 is not inhibited<br/>
&nbsp;&nbsp;&nbsp;&nbsp;And steep approach is selected<br/>
&nbsp;&nbsp;&nbsp;&nbsp;When the rate of descent is at least `<rate of descent>` feet per minute<br/>
&nbsp;&nbsp;&nbsp;&nbsp;And the height above terrain is between 150 and `<height>` feet<br/>
&nbsp;&nbsp;&nbsp;&nbsp;Then a Mode 1 warning alert is emitted within 2 seconds<br/>

&nbsp;&nbsp;&nbsp;&nbsp;**Examples**:

| rate of descent | height |
|-----------------|--------|
| 1909            | 150    |
| 2050            | 300    |
| 10100           | 1958   |
