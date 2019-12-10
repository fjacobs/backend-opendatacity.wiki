RSocket info

  frame contents --

    //< --------------- FRAME HEADER ----------------- >  <-- Payload------------------->
    // |                 |                |             |
    // |-- Stream ID --  | --Frame Type-- | --Flags--   | - Data --
    //
    // | 31 bits int     |  6 bits        | 10 bits     |
    // | client odd #    |                |             |
    // | receiver even#  |                |             |

 Or frame with metadata attached --

   //< --------------- FRAME HEADER --------------------->  MetaData Length| MetaData Payload-> | <--Data Payload --->
   // |                 |                |                |                |                    |                       |
   // |-- Stream ID --  | --Frame Type-- | --Flags--      | -- Length --   |                    |                       |
   //                                                                      |                    |                       |
   // | 31 bits int     |  6 bits        | 10 bits        |                |                    |                       |
   // | client odd #    |                |(metadata flag  |                |                    |                       |
   // | receiver even#  |                |set to enabled) |                |                    |                       |


    Frame Types --

    SETUP - Connection setup. Always uses Stream ID 0.
    REQUEST_RESPONSE - Used in request/response model. Request a single message.
    REQUEST_STREAM - Used in request/stream model. Request a stream of messages.
            REQUEST_FNF - Used in fire-and-forget model. Sends a message.
            REQUEST_CHANNEL - Used in channel model. Request a stream of messages in both directions.
    REQUEST_N - Request more items. Used for flow control.
    PAYLOAD - Payload of a message. Use flags for different states.
    ERROR - Error at connection or application level.
    CANCEL - Cancel the outstanding request.

    REQUEST_STREAM --
    In request/stream model, Requester sends a REQUEST_STREAM frame, Responser sends zero or multiple PAYLOAD frames.
    The PAYLOAD frame with Complete flag indicates that the stream is closed.