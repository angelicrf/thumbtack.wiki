# Main Class
## Responsibility: GPS sensor data, Collaborator: GPS Class
## Responsibility: Save GPS marker, Collaborator: Local Data Class
## Responsibility: Load GPS markers, Collaborator: Local Data Class
## Responsibility: Display map, Collaborator: Display Map Class

# GPS Class
## Responsibility: GPS sensor data, Collaborator: Main Class
## Responsibility: GPS sensor data, Collaborator: Local Data Class
## Responsibility: Display map, Collaborator: Display Map Class

# Local Data Class
## Responsibility: Load GPS markers, Collaborator: Main Class
## Responsibility: Save GPS marker, Collaborator: Main Class
## Responsibility: Save GPS marker, Collaborator: GPS Class

# Display Map Class
## Responsibility: Display map, Collaborator: Main Class
## Responsibility: Display map, coordinator: GPS Class