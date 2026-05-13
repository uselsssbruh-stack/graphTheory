# Graph Theory - Campus Crowd Flow Visualizer

A smart crowd flow visualization system using Graph Theory algorithms for campus pathfinding and crowd simulation. Visualize optimal routes and crowd movement patterns in real-time.

## Overview

Graph Theory is an interactive web application that demonstrates practical applications of graph algorithms in crowd flow optimization and pathfinding. It uses a visual node-edge representation to show campus layouts and simulates crowd movement patterns to find optimal paths and traffic flow.

## Features

- **Interactive Graph Visualization**: Visual representation of campus as a graph with nodes and edges
- **Pathfinding Algorithms**: Implement and visualize various pathfinding algorithms (Dijkstra, BFS, DFS, A*)
- **Crowd Simulation**: Real-time crowd movement and flow optimization
- **Dynamic Route Planning**: Find optimal paths based on crowd density and distances
- **Visual Analytics**: See algorithm execution step-by-step
- **Responsive Design**: Works seamlessly on desktop and tablet devices
- **Smooth Animations**: Framer Motion for fluid transitions and interactions

## Tech Stack

- **Frontend Framework**: React 18.3
- **Build Tool**: Vite 5.4
- **Routing**: React Router DOM 6.26
- **Graph Visualization**: XYFlow 12.4 (React Flow)
- **State Management**: Zustand 4.5
- **Animation**: Framer Motion 11.3
- **Icons**: Lucide React 0.441
- **Styling**: CSS with modern utilities

## Installation

### Prerequisites
- Node.js 16+ and npm

### Setup

1. Clone the repository:
```bash
git clone git@github.com:uselsssbruh-stack/graphTheory.git
cd graphTheory
```

2. Install dependencies:
```bash
npm install
```

## Usage

### Development Mode

```bash
npm run dev
```

Open your browser and navigate to `http://localhost:5173`

### Production Build

```bash
npm run build
```

### Preview Build

```bash
npm run preview
```

## Project Structure

```
graphTheory/
├── src/
│   ├── components/        # React components
│   ├── pages/            # Page components
│   ├── hooks/            # Custom React hooks
│   ├── store/            # Zustand store
│   ├── utils/            # Utility functions
│   ├── App.jsx           # Main app component
│   └── main.jsx          # Entry point
├── public/               # Static assets
├── index.html            # HTML entry point
├── vite.config.js        # Vite configuration
├── package.json          # Project metadata
└── README.md
```

## Graph Algorithms Implemented

### Pathfinding Algorithms

1. **Dijkstra's Algorithm**: Finds shortest path with weighted edges
2. **Breadth-First Search (BFS)**: Finds shortest path unweighted
3. **Depth-First Search (DFS)**: Graph traversal
4. **A* Algorithm**: Heuristic-based shortest path finding

### Graph Theory Concepts

- **Nodes**: Represent locations/checkpoints on campus
- **Edges**: Represent pathways between locations
- **Weights**: Distance, time, or crowd capacity
- **Shortest Path**: Optimal route finding
- **Crowd Flow**: Multi-path distribution

## Features Explained

### Interactive Visualization

- Drag and drop nodes to reorganize the graph
- Add or remove edges to modify connectivity
- Set weights to represent distances or capacity
- Real-time graph updates

### Pathfinding Visualization

- Step-by-step algorithm execution
- Color-coded nodes and edges to show progress
- Animated path highlighting
- Performance metrics display

### Crowd Simulation

- Multiple agents moving simultaneously
- Dynamic pathfinding based on crowd density
- Congestion visualization
- Flow optimization suggestions

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Performance

- Optimized React rendering with hooks
- Efficient graph algorithms
- Smooth 60 FPS animations
- Minimal memory footprint

## Use Cases

- **Campus Navigation**: Help students find optimal routes
- **Crowd Management**: Predict and manage crowd flow
- **Emergency Evacuation**: Simulate evacuation routes
- **Urban Planning**: Analyze traffic patterns
- **Educational Tool**: Learn graph algorithms visually

## Dependencies

```
react                  # UI framework
react-dom             # React DOM rendering
react-router-dom      # Routing
@xyflow/react         # Graph visualization
zustand               # State management
framer-motion         # Animations
lucide-react          # Icons
```

## Contributing

Contributions are welcome! Please feel free to submit issues and pull requests.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Learning Resources

- [Graph Theory Basics](https://en.wikipedia.org/wiki/Graph_theory)
- [Dijkstra's Algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm)
- [A* Pathfinding](https://en.wikipedia.org/wiki/A*_search_algorithm)
- [React Flow Documentation](https://reactflow.dev/)

## Future Enhancements

- Export graph data to JSON
- Import custom campus layouts
- More algorithm visualizations
- Mobile app version
- Real-time data integration
- Advanced analytics dashboard
- Multi-graph support
- Performance profiling tools

## Support

For issues and questions, please open an issue on the GitHub repository.

## References

- Graph visualization using XYFlow (React Flow)
- Campus pathfinding and crowd flow optimization
- Interactive algorithm visualization techniques
