# Interactive-Container-Loading-Optimizer
A Lightweight Multi-Order Heuristic for Two-Dimensional Rectangular Packing: Design and Implementation of an Interactive Container Loading Optimizer
# 📦 Container Loading Optimizer

A Python-based 2D rectangular packing application that optimizes the placement of packages inside a container using a **Multi-Order Heuristic Optimization Algorithm**.

The project aims to maximize container space utilization, minimize unused space, and accommodate as many packages as possible without overlapping or exceeding container boundaries.

## 🚀 Project Overview

Container Loading Optimizer is an interactive web application built using Python and Streamlit.

Users can enter container dimensions and package details, after which the optimization algorithm evaluates multiple package arrangements and selects the best-performing layout.

The application also provides a graphical representation of the optimized arrangement along with space utilization statistics.

## ✨ Features

- **Dynamic Input:** Specify container dimensions and add multiple packages with custom IDs, widths, and heights.
- **Package Rotation:** Allows rectangular packages to rotate by 90 degrees to explore additional placement possibilities.
- **Overlap Detection:** Prevents packages from overlapping.
- **Boundary Validation:** Ensures packages remain within container dimensions.
- **Multi-Order Optimization:** Evaluates different package sorting strategies and randomized arrangements.
- **Space Utilization Analysis:** Calculates used area, unused area, and overall container utilization.
- **Visual Representation:** Displays the optimized package arrangement using Matplotlib.
- **CSV Export:** Download package placement details for further analysis.
- **Unplaced Package Detection:** Identifies packages that could not be accommodated.

## 🧠 Algorithm Used

The project implements a multi-order heuristic approach for 2D rectangular packing.

Instead of relying on a single package arrangement, the algorithm evaluates multiple possible arrangements and selects the one with the best score.

### Optimization Process

1. **Input Processing:** Collects container dimensions and package information.
2. **Package Ordering:** Arranges packages using different sorting strategies:
   - Descending package area.
   - Descending maximum dimension.
   - Descending height.
   - Descending width.
   - Original order.
   - Reverse order.
3. **Randomized Arrangements:** Generates 500 additional package orders to explore different placement possibilities.
4. **Placement Validation:** Checks container boundaries and package overlap.
5. **Rotation:** Tests both original and rotated orientations wherever applicable.
6. **Arrangement Evaluation:** Scores each arrangement based on:
   - Number of packages successfully placed.
   - Total area occupied by packages.
   - Bounding area of the placed arrangement.
7. **Best Arrangement Selection:** Returns the arrangement with the highest score.

### Scoring Strategy

The algorithm prioritizes:

1. Maximum number of packages placed.
2. Maximum total package area utilized.
3. Minimum bounding area of the arrangement.

This prioritization helps achieve better packing arrangements while reducing unused space.

## 🛠️ Technologies Used

| Technology | Purpose                                       |
| ---------- | --------------------------------------------- |
| Python     | Core programming and optimization logic       |
| Streamlit  | Interactive web application                   |
| Pandas     | Package data handling and result tables       |
| Matplotlib | Graphical visualization                       |
| Random     | Generation of randomized package arrangements |

## 📂 Project Structure

```text
Container-Loading-Optimizer/
│
├── app.py                  # Streamlit frontend
├── package.py              # Optimization algorithm and visualization
├── app.prev.py             # Previous frontend backup
│
└── README.md               # Project documentation
```

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.9 or above
- pip package manager

### Step 1: Clone the Repository

```bash
git clone git clone https://github.com/trishla1234/Interactive-Container-Loading-Optimizer.git
```

### Step 2: Navigate to the Project Directory

```bash
cd package-ai-project
```

### Step 3: Install Dependencies

```bash
pip install streamlit pandas matplotlib
```

### Step 4: Run the Application

```bash
streamlit run app.py
```

### Step 5: Open in Browser

The application will generally be available at:

```text
http://localhost:8501
```

## 📊 Application Workflow

1. Enter the container width and height.
2. Add package IDs and their respective dimensions.
3. Click **Optimize Container Loading**.
4. Wait for the optimization algorithm to evaluate possible arrangements.
5. View the optimized container layout.
6. Analyze package placement and space utilization.
7. Download the placement results as a CSV file.

## 📈 Results and Performance Metrics

The application displays the following metrics:

- **Packages Placed:** Number of successfully placed packages.
- **Space Utilization:** Percentage of container area occupied by packages.
- **Used Area:** Total area occupied by successfully placed packages.
- **Unused Area:** Remaining unoccupied container area.
- **Placement Details:** Coordinates and dimensions of each placed package.
- **Unplaced Packages:** Packages that could not be accommodated.

## 🔮 Future Scope

Potential improvements include:

- Extending the 2D packing approach to 3D container loading.
- Implementing advanced optimization techniques such as Genetic Algorithms.
- Supporting weight distribution and load balancing.
- Adding package priority and handling constraints.
- Comparing different optimization algorithms.
- Improving computational efficiency for larger datasets.

## 👩‍💻 Author

**Trishla**

B.Tech – Computer Science and Engineering (Artificial Intelligence)

## 📌 Project Summary

Container Loading Optimizer demonstrates how heuristic optimization techniques can be applied to rectangular packing problems.

By combining multiple package ordering strategies, randomized search, geometric validation, and visualization, the application provides an interactive approach to improving space utilization in 2D container loading.
