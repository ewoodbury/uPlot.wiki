## React
[Code Sandbox link](https://codesandbox.io/s/black-sun-md3js9-mq7m3)

index.js

    import React from "react";
    import ReactDOM from "react-dom";

    import MyPlot from "./MyPlot";
    
    const opts = {
      title: "MyPlot",
      width: 800,
      height: 600,
      series: [
        {},
        {
          stroke: "red"
        }
      ]
    };
    
    let now = Math.floor(new Date() / 1e3);
    
    const data = [[now, now + 60, now + 120, now + 180], [1, 2, 3, 4]];
    
    const rootElement = document.getElementById("root");
    ReactDOM.render(
      <React.StrictMode>
        <MyPlot options={opts} data={data} />
      </React.StrictMode>,
      rootElement
    );
MyPlot.js

    import React, { useEffect, useRef } from "react";
    import uPlot from "uplot";
    import "/node_modules/uplot/dist/uPlot.min.css";
    
    function MyPlot(props) {
      const plotRef = useRef();
    
      useEffect(() => {
        new uPlot(props.options, props.data, plotRef.current);
      }, [props]);
      return (
        <div>
          <div ref={plotRef} />
        </div>
      );
    }
    
    export default MyPlot;

## Vue

## Angular
