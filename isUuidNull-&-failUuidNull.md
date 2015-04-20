[UuidNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/uuids/UuidNullTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNullFailNoMessage() {
		UUID referenceNull = null;
		try
		{
			if(checker.isUuidNull(this, referenceNull))
			{
				failer.failUuidNull(this, "referenceNull");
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
	public void testObjectNullFailMessage() {
		UUID referenceNull = null;
		try
		{
			if(checker.isUuidNull(this, referenceNull))
			{
				failer.failUuidNull(this, "referenceNull", "Extra info goes here");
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
	public void testObjectNotNullNoFail() {
		UUID referenceNotNull = UUID.randomUUID();
		if(checker.isUuidNull(this, referenceNotNull))
		{
			failer.failUuidNull(this, "referenceNotNull");
		}
		assertTrue("Expected referenceNotNull to pass the null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*UuidNullTest.testObjectNullFailNoMessage: UUID 'referenceNull'(null) is null.*

*UuidNullTest.testObjectNullFailMessage: UUID 'referenceNull'(null) is null. Extra info goes here.*
