[UuidNotNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/uuids/UuidNotNullTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotNullFailNoMessage() {
		UUID referenceNotNull = UUID.randomUUID();
		try
		{
			if(checker.isUuidNotNull(this, referenceNotNull))
			{
				failer.failUuidNotNull(this, "referenceNotNull");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}

	}
	
	@Test(expected=FailFastException.class)
	public void testObjectNotNullFailMessage() {
		UUID referenceNotNull = UUID.randomUUID();
		try
		{
			if(checker.isUuidNotNull(this, referenceNotNull))
			{
				failer.failUuidNotNull(this, "referenceNotNull", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testObjectNullNoFail() {
		UUID referenceNull = null;
		if(checker.isUuidNotNull(this, referenceNull))
		{
			failer.failUuidNotNull(this, "referenceNull");
		}
		assertTrue("Expected referenceNull to pass the not-null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*UuidNotNullTest.testObjectNotNullFailNoMessage: UUID 'referenceNotNull'(7dd11f44-c87f-4e9a-9dba-7029d6a6035d) is NOT null.*

*UuidNotNullTest.testObjectNotNullFailMessage: UUID 'referenceNotNull'(61253330-8b19-49ca-9f08-de3182bc64be) is NOT null. Extra info goes here.*
