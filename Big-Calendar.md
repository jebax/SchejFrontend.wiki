Installation:

https://github.com/intljusticemission/react-big-calendar

(follow the use & setup from above link and then click react-big-calendar under Starters to see an example)
if first time creating, type npm install moment in the command line (we think each moment is a blue bar in the calendar)

Summary:

Import into app.js and create a Calendar.js file that looks like so:

import React, { Component } from 'react'
import BigCalendar from 'react-big-calendar'
import moment from 'moment'
import 'react-big-calendar/lib/css/react-big-calendar.css'
const localizer = BigCalendar.momentLocalizer(moment)

export default class Calendar extends Component {
  state = {
    events: [
      {start: new Date(),
        end: new Date(moment().add(2,'days')),
        title: 'Schej'
      }]
    }

    render() {
      return(
        <div>
        <BigCalendar
          localizer = { localizer }
          defaultDate = { new Date() }
          defaultView = "month"
          events= { this.state.events }
          style={{ height: '100vh' }}
          />
        </div>
    )}
}

At the moment this creates a moment that is 2 days long from today's date and renders this as a blue bar in the calendar.

Add this class inside a div inside the render function in App.js like so <div><Calendar /></div> and make sure to import Calendar from './Calendar' at the top



