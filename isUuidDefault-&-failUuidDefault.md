[UuidDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/uuids/UuidDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectDefaultFailNoMessage() {
		UUID valueA = new UUID(0,0);
		try
		{
			if(checker.isUuidDefault(this, valueA))
			{
				failer.failUuidDefault(this, "valueA");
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
	public void testObjectDefaultFailMessage() {
		UUID valueA = new UUID(0,0);
		try
		{
			if(checker.isUuidDefault(this, valueA))
			{
				failer.failUuidDefault(this, "valueA", "Extra info goes here");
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
		UUID referenceA = null;
		if(checker.isUuidDefault(this, referenceA))
		{
			failer.failUuidDefault(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	@Test
	public void testObjectNotDefaultNoFail() {
		UUID valueA = UUID.randomUUID();
		if(checker.isUuidDefault(this, valueA))
		{
			failer.failUuidDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectChangedDefaultFail() {
		UUID valueA = UUID.randomUUID();
		checker.setUuidDefault(valueA);
		try
		{
			if(checker.isUuidDefault(this, valueA))
			{
				failer.failUuidDefault(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}

***

*UuidDefaultTest.testObjectChangedDefaultFail: UUID 'valueA'(7ec47971-1787-4467-89a6-e7be7051e364) is default(7ec47971-1787-4467-89a6-e7be7051e364).*

*UuidDefaultTest.testObjectDefaultFailMessage: UUID 'valueA'(00000000-0000-0000-0000-000000000000) is default(00000000-0000-0000-0000-000000000000). Extra info goes here.*

*UuidDefaultTest.testObjectDefaultFailNoMessage: UUID 'valueA'(00000000-0000-0000-0000-000000000000) is default(00000000-0000-0000-0000-000000000000).*
