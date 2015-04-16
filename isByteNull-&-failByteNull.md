[ByteNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/bytes/ByteNullTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNullFailNoMessage() {
		Byte referenceNull = null;
		try
		{
			if(checker.isByteNull(this, referenceNull))
			{
				failer.failByteNull(this, "referenceNull");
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
		Byte referenceNull = null;
		try
		{
			if(checker.isByteNull(this, referenceNull))
			{
				failer.failByteNull(this, "referenceNull", "Extra info goes here");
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
		Byte referenceNotNull = new Byte((byte)0);
		if(checker.isByteNull(this, referenceNotNull))
		{
			failer.failByteNull(this, "referenceNotNull");
		}
		assertTrue("Expected referenceNotNull to pass the null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ByteNullTest.testObjectNullFailNoMessage: Byte 'referenceNull'(null) is null.*

*ByteNullTest.testObjectNullFailMessage: Byte 'referenceNull'(null) is null. Extra info goes here.*