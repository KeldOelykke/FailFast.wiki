[ByteDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/bytes/ByteDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectDefaultFailNoMessage() {
		byte valueA = 0;
		try
		{
			if(checker.isByteDefault(this, valueA))
			{
				failer.failByteDefault(this, "valueA");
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
		byte valueA = 0;
		try
		{
			if(checker.isByteDefault(this, valueA))
			{
				failer.failByteDefault(this, "valueA", "Extra info goes here");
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
		Byte referenceA = null;
		if(checker.isByteDefault(this, referenceA))
		{
			failer.failByteDefault(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	@Test
	public void testObjectNotDefaultNoFail() {
		byte valueA = 1;
		if(checker.isByteDefault(this, valueA))
		{
			failer.failByteDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectChangedDefaultFail() {
		byte valueA = 1;
		checker.setByteDefault(valueA);
		try
		{
			if(checker.isByteDefault(this, valueA))
			{
				failer.failByteDefault(this, "valueA");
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

*ByteDefaultTest.testObjectChangedDefaultFail: Byte 'valueA'(1) is default(1).*

*ByteDefaultTest.testObjectDefaultFailMessage: Byte 'valueA'(0) is default(0). Extra info goes here.*

*ByteDefaultTest.testObjectDefaultFailNoMessage: Byte 'valueA'(0) is default(0).*
