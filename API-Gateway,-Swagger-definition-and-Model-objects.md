This API works with the following four Lambda functions `SaveTurnsStats`, `InitHoverboard`, `TamperCheck`, and `TripReport`

####Swagger definition

```json 
{
  "swagger": "2.0",
  "info": {
    "version": "2016-11-10T00:59:24Z",
    "title": "Hoverboard"
  },
  "host": "hq4u0jmh74.execute-api.us-west-2.amazonaws.com",
  "basePath": "/beta",
  "schemes": [
    "https"
  ],
  "paths": {
    "/hoverboard-data/inithoverboard": {
      "put": {
        "consumes": [
          "application/json"
        ],
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "200 response",
            "schema": {
              "$ref": "#/definitions/Empty"
            }
          }
        },
        "x-amazon-apigateway-integration": {
          "passthroughBehavior": "when_no_templates",
          "httpMethod": "POST",
          "requestTemplates": {
            "application/json": "#set($inputRoot = $input.path('$'))\n{\n  \"HoverBoardConfig\" : {\n    \"HoverBoardNumber\" : 42,\n    \"HoverBoardOwner\" : 42,\n    \"ThetaOffset\" : 42,\n    \"CurrentLimit\" : 42,\n    \"CellNumberInSeries\" : 42,\n    \"CellVoltageMinimum\" : 42,\n    \"CellVoltageNominal\" : 42,\n    \"CellVoltageMaximum\" : 42,\n    \"BatteryCapacityLeft\" : 42,\n    \"BatteryCapacityRight\" : 42,\n    \"ChargerVoltageSetpoint\" : 42,\n    \"ChargerCurrentSetpoint\" : 42\n  }\n}"
          },
          "uri": "arn:aws:apigateway:us-west-2:lambda:path/2015-03-31/functions/arn:aws:lambda:us-west-2:491587043499:function:InitHoverboard/invocations",
          "responses": {
            "default": {
              "statusCode": "200"
            }
          },
          "type": "aws"
        }
      }
    },
    "/hoverboard-data/saveturnsstats": {
      "put": {
        "consumes": [
          "application/json"
        ],
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "200 response",
            "schema": {
              "$ref": "#/definitions/Empty"
            }
          }
        },
        "x-amazon-apigateway-integration": {
          "passthroughBehavior": "when_no_templates",
          "httpMethod": "POST",
          "requestTemplates": {
            "application/json": "#set($inputRoot = $input.path('$'))\n{\n  \"TurnStats\" : {\n    \"HoverBoardSpeed\" : 42,\n    \"HoverBoardVoltage\" : 42,\n    \"HoverBoardCurrent\" : 42,\n    \"GroundAngleMeasured\" : 42\n  }\n}"
          },
          "uri": "arn:aws:apigateway:us-west-2:lambda:path/2015-03-31/functions/arn:aws:lambda:us-west-2:491587043499:function:SaveTurnsStats/invocations",
          "responses": {
            "default": {
              "statusCode": "200"
            }
          },
          "type": "aws"
        }
      }
    },
    "/hoverboard-data/tampercheck": {
      "put": {
        "consumes": [
          "application/json"
        ],
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "200 response",
            "schema": {
              "$ref": "#/definitions/Empty"
            }
          }
        },
        "x-amazon-apigateway-integration": {
          "passthroughBehavior": "never",
          "httpMethod": "POST",
          "requestTemplates": {
            "application/json": "#set($inputRoot = $input.path('$'))\n{\n  \"TamperComponents\" : {\n    \"McdBoardPresent\" : 42,\n    \"BmsBoardPresent\" : 42,\n    \"UserBoardPresentLeft\" : 42,\n    \"UserBoardPresentRight\" : 42,\n    \"BmpsBoardPresentLeft\" : 42,\n    \"BmpsBoardPresentRight\" : 42\n  }\n}"
          },
          "uri": "arn:aws:apigateway:us-west-2:lambda:path/2015-03-31/functions/arn:aws:lambda:us-west-2:491587043499:function:TamperCheck/invocations",
          "responses": {
            "default": {
              "statusCode": "200"
            }
          },
          "type": "aws"
        }
      }
    },
    "/hoverboard-data/tripreport": {
      "put": {
        "consumes": [
          "application/json"
        ],
        "produces": [
          "application/json"
        ],
        "responses": {
          "200": {
            "description": "200 response",
            "schema": {
              "$ref": "#/definitions/Empty"
            }
          }
        },
        "x-amazon-apigateway-integration": {
          "passthroughBehavior": "when_no_templates",
          "httpMethod": "POST",
          "requestTemplates": {
            "application/json": "#set($inputRoot = $input.path('$'))\n{\n  \"TripStats\" : {\n    \"AmpHoursPerMile\" : 42,\n    \"TripMilesTraveled\" : 42,\n    \"TripAmpHoursUsed\" : 42,\n    \"HoverBoardRangeMiles\" : 42,\n    \"HoverBoardPower\" : 42,\n    \"MotorPower\" : 42,\n    \"MotorCurrent\" : 42\n  },\n  \"Telemetry\" : {\n    \"GPSLocation\" : 42,\n    \"Altimeter\" : 42,\n    \"GyroSensorX\" : 42,\n    \"GyroSensorY\" : 42,\n    \"SonarSensorLeft\" : 42,\n    \"SonarSensorRight\" : 42\n  },\n  \"Temperature\" : {\n    \"HoverBoardMaximumTemperature\" : 42,\n    \"MotorTemperature\" : 42,\n    \"McdTemperature\" : 42,\n    \"UserBoardTemperature\" : 42,\n    \"HeadLightTemperature\" : 42,\n    \"UserBoardTemperatureLeft\" : 42,\n    \"UserBoardTemperatureRight\" : 42,\n    \"HeadLightTemperatureLeft\" : 42,\n    \"HeadLightTemperatureRight\" : 42\n  },\n  \"ForceSensors\" : {\n    \"ForceSensorOne\" : 42,\n    \"ForceSensorTwo\" : 42,\n    \"ForceSensorThree\" : 42,\n    \"ForceSensorFour\" : 42,\n    \"ForceSensorSum\" : 42\n  },\n  \"Charger\" : {\n    \"PlugVoltageActual\" : 42,\n    \"PlugCurrentActual\" : 42,\n    \"BatteryVoltageActual\" : 42,\n    \"BatteryCurrentActual\" : 42\n  },\n  \"BatteryLeft\" : {\n    \"CellVoltageLeft\" : 42,\n    \"CellTemperatureLeft\" : 42,\n    \"BatteryTemperatureLeft\" : 42,\n    \"BatteryVoltageLeft\" : 42,\n    \"BatteryCurrentLeft\" : 42,\n    \"BatteryAmpHoursLeft\" : 42\n  },\n  \"BatteryRight\" : {\n    \"CellVoltageRight\" : 42,\n    \"CellBalancerRight\" : 42,\n    \"CellTemperatureRight\" : 42,\n    \"BatteryTemperatureRight\" : 42,\n    \"BatteryVoltageRight\" : 42,\n    \"BatteryCurrentRight\" : 42,\n    \"BatteryAmpHoursRight\" : 42\n  }\n}"
          },
          "uri": "arn:aws:apigateway:us-west-2:lambda:path/2015-03-31/functions/arn:aws:lambda:us-west-2:491587043499:function:TripReport/invocations",
          "responses": {
            "default": {
              "statusCode": "200"
            }
          },
          "type": "aws"
        }
      }
    }
  },
  "definitions": {
    "Empty": {
      "type": "object",
      "title": "Empty Schema"
    }
  }
}
```

##Model definitions
Models are used as a payload for the Lambda functions. Here are the four Models i have created:

####InitHoverboard

```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "InitHoverboard",
  "type": "object",
  "properties": {
  "HoverBoardConfig": {
       "type": "object",
       "properties": {
            "HoverBoardNumber":{ "type": "integer" },
            "HoverBoardOwner": { "type": "integer" },
            "ThetaOffset": { "type": "integer" },
            "CurrentLimit": { "type": "integer" },
            "CellNumberInSeries": { "type": "integer" },
            "CellVoltageMinimum": { "type": "integer" },
            "CellVoltageNominal": { "type": "integer" },
            "CellVoltageMaximum": { "type": "integer" },
            "BatteryCapacityLeft": { "type": "integer" },
            "BatteryCapacityRight": { "type": "integer" },
            "ChargerVoltageSetpoint": { "type": "integer" },
            "ChargerCurrentSetpoint": { "type": "integer" }
    }
  }
}
}
```

####SaveTurnsStats

```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "SaveTurnsStats",
  "type": "object",
  "properties": {
  "TurnStats": {
       "type": "object",
       "properties": {
            "HoverBoardSpeed" : { "type": "integer" },
            "HoverBoardVoltage" : { "type": "integer" },
            "HoverBoardCurrent" : { "type": "integer" },
            "GroundAngleMeasured" : { "type": "integer" }
            }
}
            
    }
}
```

####TamperCheck
```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "TamperCheck",
  "type": "object",
  "properties": {
  "TamperComponents": {
       "type": "object",
       "properties": {
            "McdBoardPresent" : { "type": "integer" },
            "BmsBoardPresent" : { "type": "integer" },
            "UserBoardPresentLeft" : { "type": "integer" },
            "UserBoardPresentRight" : { "type": "integer" },
            "BmpsBoardPresentLeft" : { "type": "integer" },
            "BmpsBoardPresentRight" : { "type": "integer" }
  
    }
  }
}
}
```

####TripReport
```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "InitHoverboard",
  "type": "object",
  "properties": {
  "TripStats": {
       "type": "object",
       "properties": {
            "AmpHoursPerMile" : { "type": "integer" },
            "TripMilesTraveled" : { "type": "integer" },
            "TripAmpHoursUsed" : { "type": "integer" },
            "HoverBoardRangeMiles" : { "type": "integer" },
            "HoverBoardPower" : { "type": "integer" },
            "MotorPower" : { "type": "integer" },
            "MotorCurrent" : { "type": "integer" }
       }
  },
  "Telemetry" : {
      "type": "object",
       "properties": {
    "GPSLocation" : { "type": "integer" },
    "Altimeter" : { "type": "integer" },
    "GyroSensorX" : { "type": "integer" },
    "GyroSensorY" : { "type": "integer" },
    "SonarSensorLeft" : { "type": "integer" },
    "SonarSensorRight" : { "type": "integer" }
       }
  },
  "Temperature" : {
      "type": "object",
       "properties": {
    "HoverBoardMaximumTemperature" : { "type": "integer" },
    "MotorTemperature" : { "type": "integer" },
    "McdTemperature" : { "type": "integer" },
    "UserBoardTemperature" : { "type": "integer" },
    "HeadLightTemperature" : { "type": "integer" },
    "UserBoardTemperatureLeft" : { "type": "integer" },
    "UserBoardTemperatureRight" : { "type": "integer" },
    "HeadLightTemperatureLeft" : { "type": "integer" },
    "HeadLightTemperatureRight" : { "type": "integer" }
       }
  },
  "ForceSensors" : {
      "type": "object",
       "properties": {
    "ForceSensorOne" : { "type": "integer" },
    "ForceSensorTwo" : { "type": "integer" },
    "ForceSensorThree" : { "type": "integer" },
    "ForceSensorFour" : { "type": "integer" },
    "ForceSensorSum" : { "type": "integer" }
       }
  },
  "Charger" : {
      "type": "object",
       "properties": {
    "PlugVoltageActual" : { "type": "integer" },
    "PlugCurrentActual" : { "type": "integer" },
    "BatteryVoltageActual" : { "type": "integer" },
    "BatteryCurrentActual" : { "type": "integer" }
       }
  },
  
  "BatteryLeft" : {
      "type": "object",
       "properties": {
    "CellVoltageLeft" : { "type": "integer" },
    "CellTemperatureLeft" : { "type": "integer" },
    "BatteryTemperatureLeft" : { "type": "integer" },
    "BatteryVoltageLeft" : { "type": "integer" },
    "BatteryCurrentLeft" : { "type": "integer" },
    "BatteryAmpHoursLeft" : { "type": "integer" }
       }
  },
  "BatteryRight" : {
      "type": "object",
       "properties": {
    "CellVoltageRight" : { "type": "integer" },
    "CellBalancerRight" : { "type": "integer" },
    "CellTemperatureRight" : { "type": "integer" },
    "BatteryTemperatureRight" : { "type": "integer" },
    "BatteryVoltageRight" : { "type": "integer" },
    "BatteryCurrentRight" : { "type": "integer" },
    "BatteryAmpHoursRight" : { "type": "integer" }
  }
    }
  }
}
```

##Mapping template syntax for HoverBoardConfig
```json
#set($inputRoot = $input.path('$'))
{
  "HoverBoardConfig": {
    "HoverBoardNumber": $inputRoot.HoverBoardConfig.HoverBoardNumber,
    "HoverBoardOwner": $inputRoot.HoverBoardConfig.HoverBoardOwner,
    "ThetaOffset": $inputRoot.HoverBoardConfig.ThetaOffset,
    "CurrentLimit": $inputRoot.HoverBoardConfig.CurrentLimit,
    "CellNumberInSeries": $inputRoot.HoverBoardConfig.CellNumberInSeries,
    "CellVoltageMinimum": $inputRoot.HoverBoardConfig.CellVoltageMinimum,
	"CellVoltageNominal": $inputRoot.HoverBoardConfig.CellVoltageNominal,
	"CellVoltageMaximum": $inputRoot.HoverBoardConfig.CellVoltageMaximum,
	"BatteryCapacityLeft": $inputRoot.HoverBoardConfig.BatteryCapacityLeft,
	"BatteryCapacityRight": $inputRoot.HoverBoardConfig.BatteryCapacityRight,
	"ChargerVoltageSetpoint": $inputRoot.HoverBoardConfig.ChargerVoltageSetpoint,
	"ChargerCurrentSetpoint": $inputRoot.HoverBoardConfig.ChargerCurrentSetpoint,
#end
    ]
  }
}
```